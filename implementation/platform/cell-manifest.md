# x0k-cell-manifest: what a cell declares, apart from the world that draws it

```turtle folio:document
implementation:platform\/cell-manifest a x0k:Implementation ;
    x0k:status "draft" ;
    x0k:summary "x0k-cell-manifest: the declarations a cell manifest is made of and the parse that reads them. A slot's data binding names its surface, the projection that feeds it and the intent routes the host honors; a fold route declares the read set its host binds; the manifest adds the services, programs, vocabulary and claimant a cell declares. A cell host reads them without depending on x0k-ui-world-spec, which re-exports them under their old paths." ;
    x0k:concerns "cell-manifest", "surface-binding", "read-set", "intent-routes", "ts-rs" ;
    x0k:cites implementation:entity-graph\/world-spec\/spec,
        implementation:malleable-runtime\/cell-dispatch,
        implementation:malleable-runtime\/cell-faces,
        architecture:cell-substrate,
        architecture:read-set-binding ;
    x0k:motivatedBy intent:b316aa26-cb8d-c7a7-55e4-0ed13d3700a0 ;
    folio:tangleCrate "crates/x0k-cell-manifest" ;
    folio:tangleRoot "src/lib.rs" .
```

A cell's manifest says what the cell routes, reads and runs: the slot it
binds and the surface that slot mounts, the intent routes the host honors
from it, the read set each fold route declares, and the services,
programs and vocabulary the cell declares. This crate holds those
declarations and the parse that reads a manifest, and nothing else.

A cell host reads a manifest to dispatch a verb and draws no world. It
depends on this crate, not on `x0k-ui-world-spec`, so a change to the
world evaluator rebuilds no cell host: neither `x0k-operations` nor the
daemons and MCP servers above it. `x0k-ui-world-spec` depends on this
crate and re-exports what it declares under the paths its callers already
name: the binding types from `spec` (`spec::SurfaceRef`,
`spec::ReadSetDeclaration` and the rest) and the manifest module whole as
`cell_manifest`.

The crate is in `x0k-ui-render-vello`'s wasm32 graph through world-spec,
so it takes pure, wasm-safe libraries only: serde, `ts-rs` for the web
bindings, `anyhow` for the parse's errors, and the runtime contract for
the operation limits a service grant carries.

<a name="chunk-manifest"></a><sub>[`Cargo.toml`](../../crates/x0k-cell-manifest/Cargo.toml) · `#manifest`</sub>

```toml {#manifest file="Cargo.toml"}
[package]
name = "x0k-cell-manifest"
version = "0.1.0"
edition = { workspace = true }
license = "MIT"
description = "The declarations a cell manifest is made of (a slot's surface, data source and intent routes; a fold route's read set; services, programs, vocabulary and claimant) and the parse that reads a manifest, apart from the world evaluator."
repository = "https://github.com/0k-dot-computer/x0k-haliwell"
readme = "../../README.md"
keywords = ["haliwell", "wasm", "wasmtime", "capabilities", "sandbox"]

# In x0k-ui-render-vello's wasm32 graph through x0k-ui-world-spec: pure,
# wasm-safe libraries only.
[dependencies]
anyhow = "1.0"
serde = { workspace = true, features = ["derive"] }
serde_json = { workspace = true }
ts-rs = { workspace = true }
# The operation limits a declared service grant carries, and the shape
# derive a read narrowing carries.
x0k-runtime-contract = { path = "../x0k-runtime-contract", version = "0.1.0" }
# The shape derive's expansion names `x0k_datum`.
x0k-datum = { path = "../x0k-datum", version = "0.1.0" }

[features]
# Code-only feature gating tests that inspect the monorepo's `substrate/cells/`
# directory; enabled by default in the monorepo and severed at publication.
default = []
x0k-checkout = [] # severed in this publication: not supported here; the crate declares it, this publication does not enable it
```

The crate has three modules: `binding`, the schema a slot binding and a
read-set declaration are written in; `cell_manifest`, the manifest read
as a cell; and `read_program`, the program that answers a cell's view
and the input a host gathers for it ("A read program and its input").
The root re-exports them, so a host names
`x0k_cell_manifest::CellManifest` and `x0k_cell_manifest::ReadSetDeclaration`.

<a name="chunk-lib"></a><sub>[`src/lib.rs`](../../crates/x0k-cell-manifest/src/lib.rs) · `#lib`</sub>

```rust {#lib file="src/lib.rs"}
//! What a cell declares: a slot's surface, data source and intent routes,
//! a fold route's read set, and the manifest that carries them. See
//! `corpora/x0k/implementation/platform/cell-manifest.md`.

/// The binding schema: a surface reference, a slot's data binding, its
/// intent routes and a fold route's read-set declaration.
pub mod binding;

/// A shell-view manifest read as a cell.
pub mod cell_manifest;

/// A cell's read program and the input a host gathers for it.
pub mod read_program;

pub use binding::*;
pub use cell_manifest::*;
pub use read_program::*;
```

<a name="chunk-binding-header"></a><sub>[`src/binding.rs`](../../crates/x0k-cell-manifest/src/binding.rs) · `#binding-header`</sub>

```rust {#binding-header file="src/binding.rs"}
//! The binding schema a cell manifest is written in: the surface a slot
//! mounts, the projection that feeds it, the intent routes the host honors
//! from it, and the read set a fold route declares. Each type derives `TS`,
//! so the web reads the same shapes.

use serde::{Deserialize, Serialize};
use std::collections::BTreeMap;
use ts_rs::TS;
```

## Surface references

A slot binding names the surface it mounts by a `SurfaceRef`, and so does
a world's `presentations` binding
(`x0k:implementation/entity-graph/world-spec/spec`, "Presentations"). A
`SurfaceRef` is a description, not bytes: a stable short `Name`, a pinned
content `Hash`, or a PLAN `Seed` by either, resolved against the
content-addressed surface cache by whoever mounts it. A `Page` names no
module at all: the slot shows a one-document page, drawn by the host's page
editor, so a text view is a manifest like any other.

<a name="chunk-surface-ref"></a><sub>[`src/binding.rs`](../../crates/x0k-cell-manifest/src/binding.rs) · `#surface-ref`</sub>

```rust {#surface-ref file="src/binding.rs"}
/// A reference to a built wasm surface module in the content-addressed
/// surface cache — a *description*, not bytes. The shell resolves it at
/// mount time; the spec and evaluator never do IO.
#[derive(Clone, Debug, PartialEq, Serialize, Deserialize, TS)]
#[ts(export)]
#[serde(rename_all = "snake_case", tag = "kind")]
pub enum SurfaceRef {
    /// The surface's stable short name (e.g. `trivial-label`), resolved
    /// through the cache's `by-name` index — follows rebuilds.
    Name { name: String },
    /// A pinned source hash, resolved to `<cache>/<hash>.wasm` —
    /// immutable, survives renames.
    Hash { hash: String },
    /// A PLAN seed in the cache's program lane, mounted through the native
    /// engine (`corpora/x0k/decisions/architecture/surfaces/cell-substrate.md`): by stable
    /// name (`<cache>/by-name/<name>.seed`, follows re-authoring) or by
    /// pinned pin-id (`<cache>/<hash>.seed`, immutable). Exactly one of
    /// the two should be set; `hash` wins when both are.
    Seed {
        #[serde(default, skip_serializing_if = "Option::is_none")]
        name: Option<String>,
        #[serde(default, skip_serializing_if = "Option::is_none")]
        hash: Option<String>,
    },
    /// A one-document page, drawn by the host's page editor rather than by
    /// a guest: no bytes to resolve. The binding's source names the
    /// document (`params.document_uri` today; a read program's answer once
    /// views gather through cell watches). Whether the page takes typing is
    /// its reading, decided by who may write the document, never by the
    /// manifest (`design:in-prose-authoring`, "Who may write, and when").
    Page {},
}
```

## Data bindings — the data seam as data

`presentations` binds a class to a portal surface, but says nothing
about *what data feeds that surface* or *what a person does inside it*.
Those two dimensions — the projection that feeds `SetData` and the
intents the host honors back — are exactly what a hand-written native
adapter (the messenger wasm pair) bakes into compiled Rust: which
projection to run, which wire shape to encode, which intent kind maps
to which host op. A `SurfaceDataBinding` lifts that whole decision set
out of the adapter and into authored data. It is the **app-slot analog
of `presentations`**: where a `PresentationBinding` re-points a class's
*portal interior*, a `SurfaceDataBinding` describes a named app slot's
full contract — the surface mounted, the projection that feeds it, and
the intent routes the host accepts from it.

The type carries no app-specific vocabulary. The messenger's
`conversation.timeline` and the files browser's `catalog.files` are two
*projections* over this one binding type — nothing here knows the word
"conversation" or "file". A projection is named by a string and
re-parameterized by `params`, so a **facet** (files shared-with-me, a
conversation's unread window) is a parameter of a projection, never a
new projection.

The intent side has the same story as the data side. `IntentAction::HostOp`
names a host handler and hands it the whole body — which means the verb's
MEANING still lives in compiled code, and a new surface offering a new
verb needs a new handler. `surface-value.md` §"The value carries its own
query and verbs" rules the other way: the actions a surface offers are
declared in the value and routed through the existing admission seam,
never compiled match arms. `IntentAction::DeclaredOp` is that — a
sequence of `OpStep`s naming actions the host ALREADY dispatches, with
their arguments taken from the intent body. It is composition, not
privilege: a step naming an action outside the host's admitted vocabulary
is refused, so declaring a verb can never reach further than binding a key
to it could.

`IntentAction::Fold` is the third route, named by cell-substrate.md §8's
"Faces project, hosts execute": the verb's meaning lives in the cell's own fold —
the PLAN value the surface mounts — rather than in a compiled handler or
a composed action sequence. The host runs the fold on the intent body and
performs the effects it requests, substrate effects directly and
everything else through the declared-service path under the same grant
ceilings as any caller; a host without a dispatch seam answers that the
verb resolved and dispatch awaits a host. `DeclaredOp` composes the
host's vocabulary; `Fold` carries the cell's.

A source's projection name is **optional**, because a projection name is
not the only way to say where rows come from. A surface may instead carry
its own *query* — `surface-value.md` §"The value carries its own query and
verbs" rules that a query-driven scope is concrete in the surface value —
and a source that does names no compiled projection at all. The query's
schema is not spelled here: it is a host concern (the shell's
`declared_feed`), read off the same source object by the host that answers
it, and this type stays the address of a feed rather than a second home for
the feed's vocabulary.

`WorldSpec` carries no `data_bindings` field. The canvas
evaluator does not consume app-slot bindings — they belong to the shell
host, exactly as `presentations` does, and their config home is a
sibling manifest (`config/surface-bindings/*.json`) rather than a
world-spec section. When the canvas learns to mount a bound slot as a
saved lens, a `WorldSpec.data_bindings` section joins the others; until
then a standalone `SurfaceBindingManifest` is the honest scope.

A source says three things, and only the first was ever compiled away.
*Where the rows come from* is the projection name or the declared query.
*What the view is a view of* is its [`ViewFocus`] — the classes in focus
and the [`BoundViewAltitude`] it stands at — which used to be implicit in
whichever handler happened to serve the slot. *What it shares with its
neighbours* is `shared`: param name → a host state path, so a value like
the frontier or the time-of-interest can be read by several views while
being owned by none of them. A pairwise coupling (this view's selection
drives that view) is the `Reproject` route below; an arrangement-global
value is a shared path. Both are wiring, and the kernel keeps them
distinct because they fail differently: a route breaks when a neighbour
leaves, a path only ever goes unset.

<a name="chunk-data-bindings"></a><sub>[`src/binding.rs`](../../crates/x0k-cell-manifest/src/binding.rs) · `#data-bindings`</sub>

```rust {#data-bindings file="src/binding.rs"}
/// Binds a named app slot to a surface, the projection that feeds its
/// `SetData`, and the intent routes the host honors from it. The
/// app-slot analog of world-spec's `PresentationBinding`: a full slot contract
/// (surface + data source + intent map) expressed as authored data
/// rather than compiled into a native adapter.
#[derive(Clone, Debug, PartialEq, Serialize, Deserialize, TS)]
#[ts(export)]
pub struct SurfaceDataBinding {
    /// Stable slot identifier the host mounts by (e.g. `"files.library"`).
    pub slot: String,
    /// The surface module mounted in the slot (reuses [`SurfaceRef`]'s
    /// `Name` | `Hash` resolution against the surface cache). A surface is
    /// one face of a cell, not its program: a cell served by its cog
    /// declares none, and the slot then mounts no guest.
    #[serde(default, skip_serializing_if = "Option::is_none")]
    #[ts(optional)]
    pub surface: Option<SurfaceRef>,
    /// The projection source feeding `SetData`.
    pub source: ProjectionSource,
    /// Intent routes the host honors. An intent whose `kind` is not
    /// listed is dropped with a warning (the honest-drop discipline).
    #[serde(default)]
    pub intents: Vec<IntentRoute>,
    /// The families of the host's native leaves the surface may compose
    /// beside its own scene (`"identity"`: a seed phrase's words and the
    /// check of them). Empty mounts the surface alone. A leaf outside
    /// the named families is refused at admission, as an unknown one is.
    #[serde(default)]
    pub leaves: Vec<String>,
}

impl SurfaceDataBinding {
    /// The binding a `Page` view mounts: `host`'s guest, projection and
    /// routes (the shell's page host), with this view's slot laid over
    /// them, its params (its document's `document_uri` first among them)
    /// over the host's, and its own routes ahead of the host's, so a page
    /// view can add or override a route. One page host draws every page,
    /// so reading and editing behave alike in all of them, and a page view
    /// is a manifest that takes no host code.
    pub fn on_page_host(&self, host: &SurfaceDataBinding) -> SurfaceDataBinding {
        let mut binding = host.clone();
        binding.slot = self.slot.clone();
        binding.source.params.extend(self.source.params.clone());
        binding.intents = self.intents.iter().chain(host.intents.iter()).cloned().collect();
        binding
    }
}

/// A projection identifier plus its FACET PARAMETERS. `params`
/// re-parameterize the SAME projection — `facet=shared-with-me`,
/// `selection=<uri>` are facets of `catalog.files`, not new
/// projections. Master/detail selection is a re-projection with a new
/// `selection` param, not a distinct source.
#[derive(Clone, Debug, Default, PartialEq, Serialize, Deserialize, TS)]
#[ts(export)]
pub struct ProjectionSource {
    /// The projection name — `"catalog.files"`, `"conversation.timeline"`,
    /// `"storage.inventory"`, … Resolved host-side to a data feed.
    ///
    /// **Optional.** A source that declares its own `query` names no
    /// compiled projection at all, and an absent key reads as the empty
    /// name: the host resolves nothing and the surface's rows come from
    /// the declared query instead. Empty is the ONLY spelling of "no
    /// compiled feed" — a projection name the host does not recognize
    /// stays what it always was, an unfilled source the guest shapes
    /// itself from its params.
    #[serde(default)]
    pub projection: String,
    /// Facet parameters the host threads into the projection.
    #[serde(default)]
    pub params: BTreeMap<String, String>,
    /// What this bound view is a view OF: its class focus, its altitude,
    /// and the lenses it foregrounds. Absent means the source says
    /// nothing about focus and the host serves the source whole, which
    /// is every binding written before this field existed.
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub focus: Option<ViewFocus>,
    /// Cross-view parameters read from SHARED STATE PATHS: param name →
    /// the host state path that carries its value. Neither view owns the
    /// value; both read the same path, and whoever writes it moves both.
    #[serde(default, skip_serializing_if = "BTreeMap::is_empty")]
    pub shared: BTreeMap<String, String>,
}

/// What a bound view is a view OF, as data rather than as a compiled
/// decision: the ontology classes in focus, the rung it stands on, and
/// the class-keyed lenses it foregrounds.
///
/// The kernel (`x0k:design/entity-graph-kernel`, §"Bound views and view
/// composition") says a bound view carries its class focus and altitude
/// as source parameters, and that two bound views over the same data at
/// different altitudes are not duplicates but different views on a
/// shared substrate. This type is that sentence. A master listing the
/// corpus and a detail showing one row are the SAME binding shape with
/// two altitudes; nothing about either is compiled.
#[derive(Clone, Debug, Default, PartialEq, Serialize, Deserialize, TS)]
#[ts(export)]
pub struct ViewFocus {
    /// The classes in focus, spelled as the fact plane spells a concept:
    /// a bare name (`seed`) or a URI (`x0k:class/Seed`). Empty focuses
    /// nothing in particular and leaves membership to the source.
    #[serde(default)]
    pub classes: Vec<String>,
    /// The rung this view stands on.
    #[serde(default)]
    pub altitude: BoundViewAltitude,
    /// Lens ids this view foregrounds, in preference order. Resolved
    /// against the host's lens registry for the focused class; an id
    /// nobody registered is a no-op with a logged warning, per
    /// `x0k:architecture/composable-ui-substrate` §"Lens registry
    /// mechanism".
    #[serde(default)]
    pub lenses: Vec<String>,
}

/// The rung a bound view stands on — the kernel's altitude, on the wire.
///
/// Altitude is not decoration: it says how much of the focused class the
/// view is showing, and therefore what the host serves it. A view at
/// `Class` is served the population of its focus; a view at `Instance`
/// is served the one entity its `selection` param names, which is why
/// master/detail needs no second source shape.
#[derive(Clone, Copy, Debug, Default, PartialEq, Eq, Serialize, Deserialize, TS)]
#[ts(export)]
#[serde(rename_all = "snake_case")]
pub enum BoundViewAltitude {
    /// The classes themselves and the predicates between them.
    Schema,
    /// One class (or a small set) in focus, its instances as the rows.
    #[default]
    Class,
    /// One entity in focus — the `selection` param names which.
    Instance,
}

/// What a fold verb reads: a registered vocabulary set, and the read-set
/// keys that set fills in the verb's body; or no set, and only the host
/// reads it names.
///
/// The keys are here rather than left to the registration on purpose. A host
/// decides which branch answered by asking whether the caller supplied the
/// read set, and a read route keeps the explicit branch for hermetic replay —
/// against a store that may never have held this vocabulary at all. Reading the
/// registration to learn the keys would make that case refuse for want of the
/// one thing it is deliberately doing without. So the operation states its
/// keys; the registration states the members, their fold rules, and the shape
/// they materialize into; and a host that takes the durable branch checks the
/// two against each other.
#[derive(Clone, Debug, PartialEq, Eq, Serialize, Deserialize, TS)]
#[ts(export)]
pub struct ReadSetDeclaration {
    /// The registered vocabulary set's stable identity; empty for a read of
    /// host reads alone, which reads nothing from the store.
    #[serde(default, skip_serializing_if = "String::is_empty")]
    pub set: String,
    /// The read-set keys this set fills in the intent body.
    #[serde(default)]
    pub keys: Vec<String>,
    /// Whether callers may supply an explicit replay value, or only the host
    /// binds this read, from its own store or through its trusted loader.
    /// Unstated, a write route binds `durable` and a read route
    /// `explicit_or_durable`: the manifest's parse settles it from the verb's
    /// side effect (`cell_manifest::parse_manifest_value`).
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub binding: Option<ReadSetBindingPolicy>,
    /// Why a write route binds other than `durable`. A manifest that states
    /// another binding for a write route and no reason is refused.
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub binding_reason: Option<String>,
    /// When present, the verb reads about one subject and the host binds
    /// only the rows that can bear on it.
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub about: Option<ReadAbout>,
    /// Host reads bound beside the keys, each under its own name: inputs a
    /// fold needs that no registered set holds (`audience_defaults`,
    /// `label_facts`, `role_expansion`; `x0k:implementation/malleable-runtime/cell-dispatch`,
    /// "Host reads"). They follow `binding` as the keys do.
    #[serde(default, skip_serializing_if = "Vec::is_empty")]
    pub host: Vec<String>,
    /// Body keys the fold derives from this read, beside the keys the host
    /// binds: a collection it builds from the rows, or an argument it would
    /// spread over them. Under a binding that refuses the caller, a body
    /// holding one is refused by name, as a declared key is.
    #[serde(default, skip_serializing_if = "Vec::is_empty")]
    pub derives: Vec<String>,
    /// Whether the fold asks the set's rows one at a time (`views.row`,
    /// `views.count`) rather than being handed them under the keys. The host
    /// reads the set as it would bind it and binds nothing; each row the fold
    /// asks is answered from that one read, and a carried call's commit is
    /// conditioned on exactly the rows its fold asked.
    #[serde(default, skip_serializing_if = "std::ops::Not::not")]
    pub lookup: bool,
    /// Rows the host reads only in part: each narrowing names a class's
    /// entities by the values one predicate holds, and the predicates such a
    /// row is read for. A body that states one of a narrowing's `whole_when`
    /// fields reads that class whole.
    #[serde(default, skip_serializing_if = "Vec::is_empty")]
    pub narrow: Vec<ReadNarrow>,
    /// The entity URI prefixes this one call reads whole despite its
    /// narrowings: set from the call's body by [`ReadSetDeclaration::narrowed_for`],
    /// never by a manifest.
    #[serde(default, skip_serializing_if = "Vec::is_empty")]
    pub read_whole: Vec<String>,
}

/// The entities of `class` whose `predicate` holds one of `values`, read
/// only for `reads`: the rows a fold needs a few facts of, such as closed
/// work whose status and parent are all that readiness asks. Which entities
/// hold the values is the store's declared index on `predicate`, under its
/// fold rule; a store whose index does not answer it reads the class whole.
#[derive(Clone, Debug, PartialEq, Eq, Serialize, Deserialize, TS, x0k_runtime_contract::shape::Shape)]
#[ts(export)]
pub struct ReadNarrow {
    /// The class narrowed.
    pub class: String,
    /// The predicate whose values pick the narrowed entities.
    pub predicate: String,
    /// The values, as text, that pick them.
    pub values: Vec<String>,
    /// The predicates a narrowed row is read for, as its facts are stored.
    pub reads: Vec<String>,
    /// Body fields any of which, stated, read the class whole.
    #[serde(default, skip_serializing_if = "Vec::is_empty")]
    pub whole_when: Vec<String>,
    /// Body fields that read the class whole only when they hold one of
    /// their values.
    #[serde(default, skip_serializing_if = "Vec::is_empty")]
    pub whole_when_in: Vec<FieldValues>,
    /// Body fields naming entities, by id or id prefix under `prefix`, that
    /// one call reads whole while the rest stays narrowed.
    #[serde(default, skip_serializing_if = "Vec::is_empty")]
    pub whole_for: Vec<EntityField>,
}

/// A body field and the values that make it count.
#[derive(Clone, Debug, PartialEq, Eq, Serialize, Deserialize, TS, x0k_runtime_contract::shape::Shape)]
#[ts(export)]
pub struct FieldValues {
    pub field: String,
    pub values: Vec<String>,
}

/// A body field whose text names entities: an id, or the start of one,
/// under the entity URI prefix `prefix`.
#[derive(Clone, Debug, PartialEq, Eq, Serialize, Deserialize, TS, x0k_runtime_contract::shape::Shape)]
#[ts(export)]
pub struct EntityField {
    pub field: String,
    pub prefix: String,
}

impl ReadSetDeclaration {
    /// This declaration as a call with `body` reads it: without the
    /// narrowings the body reads whole (a `whole_when` field it states, or a
    /// `whole_when_in` field holding one of its values), and reading whole
    /// the entities the kept narrowings' `whole_for` fields name.
    pub fn narrowed_for(&self, body: &serde_json::Value) -> ReadSetDeclaration {
        let stated = |field: &str| body.get(field).filter(|value| !value.is_null());
        let mut declaration = self.clone();
        declaration.narrow.retain(|narrow| !narrow.whole_when.iter().any(|field| stated(field).is_some())
            && !narrow.whole_when_in.iter().any(|named| stated(&named.field)
                .and_then(serde_json::Value::as_str).is_some_and(|value| named.values.iter().any(|wanted| wanted == value))));
        declaration.read_whole = declaration.narrow.iter().flat_map(|narrow| narrow.whole_for.iter())
            .filter_map(|named| stated(&named.field).and_then(serde_json::Value::as_str)
                .filter(|value| !value.is_empty()).map(|value| format!("{}{value}", named.prefix)))
            .collect();
        declaration
    }
}

/// A read about one subject: a verb that answers for one entity names the
/// body field that carries it, and the host binds a row of the declared keys
/// only when that row's own `field` names the same subject, or when the
/// row's class is one the verb reads whole. It narrows what the host hands
/// the fold, never what the fold is allowed to conclude: a declaration is
/// sound only when the fold ignores every row it drops, and the fold keeps
/// its own selection for the explicit reads a caller supplies.
///
/// Values compare as the fold compares them — as PLAN naturals — so a
/// missing field, a non-text value and the empty text all name the empty
/// subject, and trailing NUL bytes are not significant.
#[derive(Clone, Debug, PartialEq, Eq, Serialize, Deserialize, TS)]
#[ts(export)]
pub struct ReadAbout {
    /// The field naming the subject, in the intent body and in each row.
    pub field: String,
    /// The row field carrying a row's asserted class.
    pub class_key: String,
    /// Classes read whole, whatever subject their rows name.
    #[serde(default)]
    pub whole: Vec<String>,
}

impl ReadSetDeclaration {
    /// The policy this read is bound by. A declaration no manifest settled
    /// binds `Durable`: the host reads its own store.
    pub fn policy(&self) -> ReadSetBindingPolicy {
        self.binding.unwrap_or(ReadSetBindingPolicy::Durable)
    }
}

#[derive(Clone, Copy, Debug, PartialEq, Eq, Serialize, Deserialize, TS)]
#[serde(rename_all = "snake_case")]
#[ts(export)]
pub enum ReadSetBindingPolicy {
    /// A caller that supplies a declared key replaces the read; otherwise
    /// the host reads its own store. A read route's default.
    ExplicitOrDurable,
    /// The host reads through a trusted loader; a caller supplies neither a
    /// declared key nor the read instant.
    HostAuthenticated,
    /// The host reads its own store; a caller supplies neither a declared
    /// key nor the read instant. A write route's default.
    Durable,
}
impl ReadSetBindingPolicy {
    /// Whether a caller is refused a declared key or the read instant.
    pub fn refuses_caller(&self) -> bool { !matches!(self, Self::ExplicitOrDurable) }
    /// Whether the read comes through a trusted loader, not the host's store.
    pub fn reads_through_loader(&self) -> bool { matches!(self, Self::HostAuthenticated) }
}

/// One intent route: the guest's intent `kind` discriminator mapped to
/// the [`IntentAction`] the host takes when it drains that intent.
#[derive(Clone, Debug, PartialEq, Serialize, Deserialize, TS)]
#[ts(export)]
pub struct IntentRoute {
    /// The JSON `kind` discriminator on the guest's `HostAction::Custom`
    /// body (e.g. `"files.materialize"`).
    pub kind: String,
    pub action: IntentAction,
}

/// What the host does with a routed intent. Tagged on `action` like
/// world-spec's `Source` and [`SurfaceRef`], so a new route kind is an additive
/// variant — including the host-pumped *needs* protocol a later wave
/// attaches here (a guest-initiated re-projection request reusing
/// [`ProjectionSource`]'s `params` as its vocabulary). This wave keeps
/// the tag namespace open and adds no pull variant.
#[derive(Clone, Debug, PartialEq, Serialize, Deserialize, TS)]
#[ts(export)]
#[serde(rename_all = "snake_case", tag = "action")]
pub enum IntentAction {
    /// An action **the host itself** compiles — `shell.toggle_sidebar`,
    /// `catalog.materialize_file` — dispatched to the handler registered
    /// under `op`, which owns typed decode + validation (the messenger
    /// `decode_composed` discipline, generalized to a per-op guard).
    ///
    /// **Never a cell's verb** (`cell-substrate` §8, 2026-09-21). The
    /// handler is a match arm inside one particular host, so a cell verb
    /// routed here answers from that host alone and from nowhere else:
    /// the cell host refuses it by construction, and the shell admits an
    /// op only against `ShellApp::command_manifest()` — its own action
    /// list, which names no cell's verbs — so the click warns and does
    /// nothing. Renamed from `Op`/`"op"` in that unit precisely so the
    /// category error is hard to write by accident; a cell verb takes
    /// [`IntentAction::Fold`].
    HostOp { op: String },
    /// Fold the intent back into a re-projection: re-run `slot`'s
    /// projection with params taken from intent-body fields. `bind`
    /// maps each body field name to the projection param it sets.
    /// Master/detail selection IS this, not a host op.
    Reproject {
        slot: String,
        #[serde(default)]
        bind: BTreeMap<String, String>,
    },
    /// A verb the surface DECLARES: a sequence of steps over actions the
    /// host's action seam already admits, composed here rather than in a
    /// compiled handler. `HostOp` names one host handler and hands it the
    /// whole intent body; this names *what to do*, in the host's own
    /// action vocabulary, so a new surface wires "click a row → select
    /// it and open the canvas" with no host change at all.
    ///
    /// It grants nothing new: every step resolves against the actions
    /// the host already dispatches for keybindings and driver actions,
    /// and a step naming anything else is refused.
    DeclaredOp {
        #[serde(default)]
        steps: Vec<OpStep>,
    },
    /// The cell's own judgment: run the mounted fold on the intent body
    /// and perform the effects it requests (cell-substrate §8, 2026-08-18
    /// amendment). `HostOp` names a compiled handler and `DeclaredOp`
    /// composes the host's admitted actions; this routes the verb to the
    /// cell's fold, so its meaning ships with the cell. Effects run under
    /// the same grant ceilings as every caller, and a host without a
    /// dispatch seam answers resolved-not-dispatched. `entry` names the
    /// fold's entry point when it differs from the route's `kind`.
    ///
    /// `reads` is the fold's read-set declaration
    /// (`x0k:architecture/read-set-binding` §1). A host binds it once before
    /// the fold runs — the caller's facts when the body carries them, the
    /// durable store when it does not — so the fold never chooses a source.
    /// Absent means the fold consumes no facts; it never means the fold
    /// sources them privately.
    Fold {
        #[serde(default)]
        entry: Option<String>,
        #[serde(default, skip_serializing_if = "Option::is_none")]
        reads: Option<ReadSetDeclaration>,
    },
    /// In the vocabulary but not routed yet — the host logs and drops,
    /// and the guest renders the affordance dimmed with honest copy.
    Declared,
}

/// One step of a declared op: an action to take, and what to hand it.
///
/// `arg` is a literal, or `$field` to take the value from that field of
/// the intent body — which is what lets one declared step carry the
/// clicked row's identity. Absent means the action takes no argument.
#[derive(Clone, Debug, PartialEq, Serialize, Deserialize, TS)]
#[ts(export)]
pub struct OpStep {
    /// The host action this step takes, in the host's action vocabulary.
    pub op: String,
    /// What to hand it: a literal, or `$field` read from the intent body.
    #[serde(default)]
    pub arg: Option<String>,
}

/// A standalone bindings manifest — the sibling-of-`presentations`
/// config home for app-slot bindings (`config/surface-bindings/*.json`).
#[derive(Clone, Debug, Default, PartialEq, Serialize, Deserialize, TS)]
#[ts(export)]
pub struct SurfaceBindingManifest {
    #[serde(default)]
    pub bindings: Vec<SurfaceDataBinding>,
}
```

Declared operation arguments support `$field` for a nonempty text field and
`$json:field` for one JSON value, encoded by the shared surface-binding adapter
with a 256 KiB limit. The receiver retains its own request validation.

A shell-view manifest can also be read as a **cell** — the same JSON,
minus the pane the shell would mount it in. That reading used to live in
`x0k-cell-faces`, which drags the rendering stack; a cell host that only
dispatches verbs has no business inheriting widgets, so the cell reading
lives here beside the binding schema it deserializes into. The one
face-shaped concern that does not move is the default manifest
*directory*: where a shell keeps its manifests is path policy, and it
stays with the faces.

<a name="chunk-cell-manifest-header"></a><sub>[`src/cell_manifest.rs`](../../crates/x0k-cell-manifest/src/cell_manifest.rs) · `#cell-manifest-header`</sub>

```rust {#cell-manifest-header file="src/cell_manifest.rs"}
//! A shell-view manifest read as a CELL — the same JSON, minus the
//! pane the shell would mount it in (cell-substrate §8). Beside the
//! binding schema so a face or a cell host loads a manifest without
//! inheriting any face's rendering stack.

use std::collections::BTreeMap;
use std::path::{Path, PathBuf};

use anyhow::{anyhow, Context, Result};
use serde::Deserialize;
use serde_json::Value;

use crate::binding::{SurfaceDataBinding, SurfaceRef};
```

The manifest struct ignores every key it does not name — the
`x0k_surface_value` annotation block, the source's cadence, the note
prose. That tolerance is deliberate: a cell reading must not refuse a
manifest the shell accepts.

A manifest's `write_mode` names how the cell's writes are committed
(`x0k:architecture/write-modes`). It is `converging` unless the manifest says
`leased`. A converging commit names no read. A leased commit names what its
act read, and the host conditions it on that.

A manifest's `cog` names the program a cell's instance runs, in one of two
forms. `{"source": "cog/cell.gls"}` is a Gallowglass program beside the
manifest. `{"seed": "intent"}` is an old cell's fold seed, found by name
under the programs root where the old host finds it (`by-name/intent.seed`),
which the host runs unchanged through the carrier
(`x0k:implementation/platform/cell-carrier`).

<a name="chunk-cell-manifest-type"></a><sub>[`src/cell_manifest.rs`](../../crates/x0k-cell-manifest/src/cell_manifest.rs) · `#cell-manifest-type`</sub>

```rust {#cell-manifest-type file="src/cell_manifest.rs"}
/// A cell's cog, as its manifest declares it: the program its instance
/// runs. The surface a manifest binds is a face of the cell and names no
/// program of it.
/// Execution metering policy a WebAssembly cell cog declares in its manifest.
#[derive(Debug, Clone, Copy, Default, PartialEq, Eq, Deserialize)]
#[serde(rename_all = "lowercase")]
pub enum CogMetering {
    /// Deterministic instruction fuel accounting (default for audited backend cogs).
    #[default]
    Fuel,
    /// Wall-clock epoch interruption for low-latency interactive cogs.
    Epoch,
}

#[derive(Debug, Clone, PartialEq, Eq, Deserialize)]
#[serde(untagged)]
pub enum DeclaredCog {
    /// A program's source, a path beside the manifest.
    Source { source: String },
    /// An old cell's fold seed, by name under the programs root, carried.
    Seed { seed: String },
    /// A WebAssembly cog module beside the manifest, optionally pinned by SHA-256.
    Wasm {
        module: String,
        #[serde(default)]
        sha256: Option<String>,
        #[serde(default)]
        metering: Option<CogMetering>,
    },
}

/// Why a [`DeclaredCog`] entry in a cell manifest is invalid.
#[derive(Debug, Clone, PartialEq, Eq)]
pub enum CogManifestError {
    InvalidRelativePath { field: &'static str, value: String },
    InvalidSeedName { value: String },
    InvalidSha256 { value: String },
}

impl std::fmt::Display for CogManifestError {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        match self {
            CogManifestError::InvalidRelativePath { field, value } => {
                write!(f, "{field} \"{value}\" must be a relative path inside the cell directory")
            }
            CogManifestError::InvalidSeedName { value } => {
                write!(f, "cog.seed \"{value}\" is not a valid seed name")
            }
            CogManifestError::InvalidSha256 { value } => {
                write!(f, "cog.sha256 \"{value}\" must be 64 hex characters")
            }
        }
    }
}

impl std::error::Error for CogManifestError {}

impl DeclaredCog {
    /// Validate path safety and optional digest pinning for a declared cog.
    pub fn validate(&self) -> Result<(), CogManifestError> {
        match self {
            DeclaredCog::Source { source } => validate_relative_path("cog.source", source),
            DeclaredCog::Seed { seed } => {
                if seed.is_empty() || seed.contains(['/', '\\']) || seed.starts_with('.') {
                    return Err(CogManifestError::InvalidSeedName { value: seed.clone() });
                }
                Ok(())
            }
            DeclaredCog::Wasm { module, sha256, .. } => {
                validate_relative_path("cog.module", module)?;
                if let Some(hex) = sha256 {
                    if hex.len() != 64 || !hex.bytes().all(|b| b.is_ascii_hexdigit()) {
                        return Err(CogManifestError::InvalidSha256 { value: hex.clone() });
                    }
                }
                Ok(())
            }
        }
    }
}

fn validate_relative_path(field: &'static str, rel: &str) -> Result<(), CogManifestError> {
    let path = std::path::Path::new(rel);
    if rel.is_empty() || !path.components().all(|c| matches!(c, std::path::Component::Normal(_))) {
        return Err(CogManifestError::InvalidRelativePath { field, value: rel.to_string() });
    }
    Ok(())
}

/// How a cell's writes are committed (`x0k:architecture/write-modes`).
#[derive(Debug, Clone, Copy, Default, PartialEq, Eq, Deserialize)]
#[serde(rename_all = "lowercase")]
pub enum WriteMode {
    /// Any node writes, and a commit names no read: what the merged facts
    /// mean is each predicate's fold.
    #[default]
    Converging,
    /// One node holds the area and applies its acts one at a time, and a
    /// commit names what its act read.
    Leased,
}

/// One shell-view manifest, read as a CELL rather than as a view: the
/// same file, minus the pane the shell would mount it in.
#[derive(Debug, Deserialize)]
pub struct CellManifest {
    /// The cell's name — the file stem, and the shell's registry key.
    pub view: String,
    #[serde(default)]
    pub title: Option<String>,
    /// Surface reference, declared feed, and intent routes — the
    /// binding schema itself, never a cell-local copy.
    pub binding: SurfaceDataBinding,
    /// The tool the declared feed names, when the source declares an
    /// `mcp-tool` query. Lifted from the raw source object, which is
    /// where the host's query vocabulary lives.
    #[serde(skip)]
    pub feed: Option<DeclaredFeed>,
    /// The services this cell's fold may reach, each with the grant it
    /// is reached under. Empty means the fold performs substrate
    /// effects and nothing else.
    #[serde(default)]
    pub services: Vec<DeclaredService>,
    /// The vocabulary sets this cell's routes read, each stated as the
    /// concepts it holds. A host puts these on the spine before the
    /// first durable read binds one.
    #[serde(default)]
    pub vocabulary: Vec<DeclaredVocabulary>,
    /// What this cell is obliged to read and may bid, when it claims at
    /// all. Absent on a cell that writes no claims, which is most of
    /// them; a host states it on the spine as one declaration.
    #[serde(default)]
    pub claimant: Option<DeclaredClaimant>,
    /// The shared programs this cell's fold may dispatch as sub-folds,
    /// keyed by the name the fold's effect tag uses
    /// (`cell-substrate` §8, 2026-09-21 amendment). Each value names a
    /// seed the same program lane delivers; a program the table does
    /// not name is not reachable.
    #[serde(default)]
    pub programs: BTreeMap<String, DeclaredProgram>,
    /// The program this cell's instance runs as a cog on the machine
    /// (`machine-of-cogs` §2). Absent on a cell dispatched as a fold of
    /// its seed.
    #[serde(default)]
    pub cog: Option<DeclaredCog>,
    /// The program that answers the cell's view, and what a host gathers
    /// as its input ("A read program and its input"). Absent on a cell
    /// whose view no program answers.
    #[serde(default)]
    pub read_program: Option<crate::read_program::DeclaredReadProgram>,
    /// By ref pattern, the world-free program answering the document a
    /// transclusion of a matching ref shows ("Excerpts"). Empty on a cell
    /// that declares none.
    #[serde(default)]
    pub excerpts: crate::read_program::DeclaredExcerpts,
    /// How the cell's writes are committed; `converging` when unstated.
    #[serde(default)]
    pub write_mode: WriteMode,
    /// Why the cell writes in that mode, and for a leased cell what holds
    /// its lease.
    #[serde(default)]
    pub write_mode_reason: Option<String>,
    /// Fold route kinds admitted for autonomous fact-driven reconciliation.
    #[serde(default)]
    pub reconciliation: Vec<String>,
    /// Required caller fields by route kind. Absent means unknown;
    /// an empty list explicitly declares no required caller fields.
    #[serde(default)]
    pub caller_inputs: BTreeMap<String, Vec<String>>,
    /// The cell's own policy numbers, named, as data: the bounds and
    /// delays its fold decides by, stated where a reader of the manifest
    /// sees them rather than as constants inside the seed. A route reads
    /// them as the host read `parameters`; empty means the cell states none.
    #[serde(default)]
    pub parameters: BTreeMap<String, Value>,
    /// The commands the view's guest answers ("A view's own commands").
    /// Empty means the guest answers none.
    #[serde(default)]
    pub commands: Vec<DeclaredCommand>,
    /// The operations this cell declares, as **data** — the
    /// `operation-surface` §12 descriptor per verb, carried by the
    /// manifest because a cell ships its manifest and not the corpus
    /// (operator, 2026-09-21, resolving `applications-are-tenants`'
    /// descriptor-registry question; `cell-substrate` §8, "What the
    /// manifest carries").
    ///
    /// A sibling of `binding`, not a member of it, for the same reason
    /// `services`, `vocabulary` and `programs` are: `binding` is the
    /// VIEW's affair — which guest intent kind reaches which route —
    /// while an operation is the cell's regardless of any surface. The
    /// design's pinned `x0k:interface` block models them the same way,
    /// as sibling `verbs:` and `routes:` maps keyed by verb.
    ///
    /// Distinct from `caller_inputs` above, which overlaps only by
    /// accident: that states required fields for *autonomous
    /// reconciliation*, and this states what a *face* renders.
    #[serde(default)]
    pub operations: Vec<CellOperation>,
    /// Shared operation wire schemas. The fold remains the behavioral owner;
    /// these declarations project client data types without a compiled cell.
    #[serde(default, rename = "$defs")]
    pub wire_definitions: BTreeMap<String, Value>,

}

/// One operation a cell declares, in the form every face projects from.
/// Before 2026-09-21 these lived in a compiled `OPERATIONS` table inside
/// the cell's own crate, which meant faces could only be generated where
/// that crate was linked — the same "reachable only where it was
/// compiled" property `cell-substrate` §8 removed from verbs.
///
/// `description` and `input_schema` carry the MCP `tools/list` shape
/// VERBATIM, because that shape already exists in this tree: a cell's
/// `operations.json` — the checked artifact a `descriptor_source` service
/// declares — is exactly a tools/list projection. A face passes
/// `input_schema` through without transforming it. The manifest spells
/// the key `input_schema` because every other key here is snake_case
/// (`side_effect`, `caller_inputs`, `read_set_type`); the VALUE is the
/// MCP one, which is the part a consumer reuses.
#[derive(Debug, Clone, Deserialize)]
pub struct CellOperation {
    /// The namespaced verb, spelled as the route kind: `thoughthook.catch`.
    /// The face spellings are DERIVED from it, never declared beside it —
    /// `verb_tool_name` for the tool name, the same substitution with
    /// hyphens for the CLI subcommand. An earlier revision of this struct
    /// carried `cli` and `tool` as fields, and within hours doc-author's
    /// manifest declared `doc_author_select` where the convention derives
    /// `doc-author_select`, silently renaming every one of that cell's
    /// tools. Declaring what is derivable is a drift surface, which is the
    /// defect this whole block exists to remove.
    pub verb: String,
    /// `operation-surface` §12's side-effect class: `read_only`,
    /// `idempotent_write`, `non_idempotent` or `long_running`. A face
    /// renders it as the repeat-safety the caller is owed, and a generic
    /// host stops having to assume the worst for every verb.
    pub side_effect: String,
    /// What the verb does, as every face's help and `tools/list` render it.
    /// Not derivable from anything: it is prose a person writes.
    pub description: String,
    /// The JSON Schema for the verb's arguments, as `tools/list`'s
    /// `inputSchema`. Not derivable either, and for a reason worth naming:
    /// a fold's entry takes untyped `Json`, so nothing in the cell says
    /// which fields it reads. If a fold ever declares its entry types, this
    /// becomes a projection of them rather than a second statement.
    ///
    /// Defaults to the empty object schema — which says "no arguments",
    /// and is distinct from a cell that has not declared its schema at
    /// all, a state the manifest expresses by carrying no operation for
    /// that verb.
    #[serde(default = "empty_input_schema")]
    pub input_schema: Value,
    /// What the verb reads, by name, for a reader that wants to know when
    /// to ask again (`x0k:implementation/malleable-runtime/cell-wakes`).
    /// Absent means nothing says when it moves, so a reader stays on the
    /// cadence its world declares.
    #[serde(default)]
    pub woken_by: Vec<String>,
    /// Whether the owner's other devices may read the verb from this node
    /// (`x0k:implementation/sync/reads-across-nodes`). Only a verb that
    /// declares `read_only` is ever served this way.
    #[serde(default)]
    pub fleet_read: bool,
    /// Optional declared reply shape. Absence means unknown, never an empty
    /// reply. Native MCP advertisement remains separately gated on its envelope.
    #[serde(default)]
    pub output_schema: Option<Value>,
    /// The top-level input fields the cog never journals: the host holds
    /// each in memory and the journal keeps its digest
    /// (`x0k:implementation/malleable-runtime/never-journaled`). A cell that
    /// is not carried is refused a call that gives one. Each names, once, a
    /// property `input_schema` declares at its top level, or the manifest
    /// does not load ("A never-journaled field is one the operation takes").
    #[serde(default)]
    pub never_journaled: Vec<String>,
    /// Whether a call of the verb is withdrawable: its rows are sealed under
    /// the call's own key, so withdrawing the call destroys the key and
    /// every copy of its content becomes unreadable
    /// (`x0k:implementation/platform/runtime-sealed-calls`). A value that
    /// is not a boolean does not load.
    #[serde(default)]
    pub withdrawable: bool,
    /// Who may ask the verb, its caller class: `model`, `adapter`,
    /// `person` or `any`. Absent means `model`, which admits every caller
    /// the host admits ("Who may ask an operation"). A class the manifest
    /// names that is none of the four does not load.
    #[serde(default)]
    pub callers: CallerClass,
}


fn empty_input_schema() -> Value {
    serde_json::json!({ "type": "object", "properties": {}, "required": [] })
}



/// The manifest-named tool a live read dials, and where its rows sit in
/// the reply.
#[derive(Debug, Clone, PartialEq)]
pub struct DeclaredFeed {
    pub tool: String,
    pub rows_at: Option<String>,
}
```

### A never-journaled field is one the operation takes

A field an operation declares never journaled is protected only when the
host finds it in a call's body. The host looks each declared name up as a
top-level key of the body, and nothing deeper
(`x0k:implementation/malleable-runtime/never-journaled`). A name no body
holds protects nothing, and nothing refuses it. Say the memory cell's
`memo` declared `contnet` for `content`, or `content.text` for the text
inside `content`. Its content would reach the journal while the manifest
says it never does.

So the manifest is checked as it loads. Each name in an operation's
`never_journaled` is a key of its `input_schema`'s top-level `properties`,
and is named once. A dotted name is no top-level key, so it is refused,
as is an empty name or a field the operation does not take. An operation
that declares no schema takes no arguments (the empty object schema), so
any field it names is refused. A name listed twice is refused too: the
declaration is a set, and a repeat in it is a slip its author should see.

The refusal names the cell, the operation and the field.
`parse_manifest_value` runs the check beside the binding and command
checks. Every face and host that loads the manifest through this crate
refuses it, and a pin admits no cell whose manifest does not load
(`x0k:implementation/malleable-runtime/cell-faces`).

<a name="chunk-check-never-journaled"></a><sub>[`src/cell_manifest.rs`](../../crates/x0k-cell-manifest/src/cell_manifest.rs) · `#check-never-journaled`</sub>

```rust {#check-never-journaled file="src/cell_manifest.rs"}
impl CellManifest {
    /// Refuse an operation whose `never_journaled` names a field its
    /// `input_schema` does not declare at the top level, or names one twice.
    fn check_never_journaled(&self) -> Result<()> {
        for operation in &self.operations {
            let declared = operation.input_schema["properties"].as_object();
            let mut named = std::collections::BTreeSet::new();
            for field in &operation.never_journaled {
                if !declared.is_some_and(|properties| properties.contains_key(field)) {
                    return Err(anyhow!("never_journaled: the cell {}'s operation {} names the field {field:?}, \
                         and its input_schema declares no top-level property of that name", self.view, operation.verb));
                }
                if !named.insert(field.as_str()) {
                    return Err(anyhow!("never_journaled: the cell {}'s operation {} names the field {field:?} twice",
                        self.view, operation.verb));
                }
            }
        }
        Ok(())
    }
}
```

What a cell declares never journaled is read from its checked manifest
alone, by every crate that seats or asks the cell: whether any operation
declares a field, which is what decides whether a host may seat the cell
before it holds the never-journaled key
(`x0k:implementation/platform/cell-cog-host`), and, by the fold entry each
route enters, the fields every route entering it declares, together.

<a name="chunk-never-journaled-declared"></a><sub>[`src/cell_manifest.rs`](../../crates/x0k-cell-manifest/src/cell_manifest.rs) · `#never-journaled-declared`</sub>

```rust {#never-journaled-declared file="src/cell_manifest.rs"}
/// The input fields the operation `verb` of `manifest` declares never
/// journaled: none when it declares none.
pub fn never_journaled_of(manifest: &CellManifest, verb: &str) -> Vec<String> {
    manifest.operations.iter().find(|operation| operation.verb == verb)
        .map(|operation| operation.never_journaled.clone()).unwrap_or_default()
}

/// What a cell's checked manifest declares never journaled: whether any
/// operation declares a field, and, by the fold entry each route enters,
/// the fields every route entering it declares, together.
#[derive(Debug, Clone, Default, PartialEq, Eq)]
pub struct NeverJournaled {
    declares: bool,
    entering: BTreeMap<String, Vec<String>>,
}

impl NeverJournaled {
    /// What `manifest`, as `parse_manifest_value` checked it, declares.
    pub fn of(manifest: &CellManifest) -> NeverJournaled {
        let mut entering: BTreeMap<String, Vec<String>> = BTreeMap::new();
        for route in &manifest.binding.intents {
            let crate::binding::IntentAction::Fold { entry, .. } = &route.action else { continue };
            let entry = entry.clone().unwrap_or_else(|| route.kind.rsplit('.').next().unwrap_or(&route.kind).to_string());
            let fields = entering.entry(entry).or_default();
            fields.extend(never_journaled_of(manifest, &route.kind));
            fields.sort();
            fields.dedup();
        }
        let declares = manifest.operations.iter().any(|operation| !operation.never_journaled.is_empty());
        NeverJournaled { declares, entering }
    }

    /// Construct a [`NeverJournaled`] declaration directly from an entry -> secret field names map.
    pub fn for_entries(entering: BTreeMap<String, Vec<String>>) -> NeverJournaled {
        let declares = entering.values().any(|fields| !fields.is_empty());
        NeverJournaled { declares, entering }
    }

    /// Whether any operation declares a never-journaled field.
    pub fn any(&self) -> bool {
        self.declares
    }

    /// The fields the routes entering `entry` declare never journaled;
    /// `None` when no fold route enters it.
    pub fn entering(&self, entry: &str) -> Option<&[String]> {
        self.entering.get(entry).map(Vec::as_slice)
    }

    /// Whether a call entering `entry` has its reply withheld once it is
    /// answered: a route entering it declares a never-journaled field.
    pub fn withholds(&self, entry: &str) -> bool {
        self.entering(entry).is_some_and(|fields| !fields.is_empty())
    }
}
```

The memory cell's `memo` carries the tests. Its schema takes `content`, an
object holding `text`, and `now`. Declaring `content` loads. A typo, the
dotted `content.text` and an empty name are each refused with the cell,
the operation and the field in the error, as is `content` named twice and
a field named by an operation that declares no schema.

<a name="chunk-test-never-journaled-declared"></a><sub>[`src/cell_manifest.rs`](../../crates/x0k-cell-manifest/src/cell_manifest.rs) · `#test-never-journaled-declared`</sub>

```rust {#test-never-journaled-declared file="src/cell_manifest.rs"}
#[cfg(test)]
mod never_journaled_tests {
    use super::*;
    use serde_json::json;

    /// The memory cell with `memo` alone, whose operation is `operation`
    /// declaring `never_journaled`.
    fn memory(mut operation: Value, never_journaled: Value) -> Result<CellManifest> {
        operation["never_journaled"] = never_journaled;
        parse_manifest_value(json!({
            "view": "memory",
            "binding": {"slot": "memory.surface", "surface": {"kind": "seed", "name": "memory"}, "source": {},
                "intents": [{"kind": "memory.memo", "action": {"action": "fold"}}]},
            "operations": [operation]
        }))
    }

    /// `memo` taking `content`, an object holding `text`, and `now`.
    fn memo(never_journaled: Value) -> Result<CellManifest> {
        memory(json!({"verb": "memory.memo", "side_effect": "non_idempotent", "description": "a memo",
            "input_schema": {"type": "object", "properties": {
                "content": {"type": "object", "properties": {"text": {"type": "string"}}},
                "now": {"type": "string"}}}}), never_journaled)
    }

    fn refusal(manifest: Result<CellManifest>) -> String {
        format!("{:#}", manifest.expect_err("the manifest is refused"))
    }

    #[test]
    fn a_field_the_schema_declares_at_the_top_level_loads() {
        let manifest = memo(json!(["content"])).expect("a declared top-level field loads");
        assert_eq!(manifest.operations[0].never_journaled, ["content"]);
        memo(json!([])).expect("an operation declaring none loads");
    }

    #[test]
    fn a_field_the_operation_does_not_take_is_refused_by_name() {
        for field in ["contnet", "content.text", ""] {
            let error = refusal(memo(json!([field])));
            for named in ["cell memory", "memory.memo", format!("{field:?}").as_str()] {
                assert!(error.contains(named), "{field:?} is refused naming {named}: {error}");
            }
        }
    }

    #[test]
    fn a_field_named_twice_is_refused_by_name() {
        let error = refusal(memo(json!(["content", "now", "content"])));
        assert!(["cell memory", "memory.memo", "\"content\"", "twice"].iter().all(|named| error.contains(named)), "{error}");
    }

    #[test]
    fn an_operation_that_declares_no_schema_takes_no_field() {
        let bare = json!({"verb": "memory.memo", "side_effect": "non_idempotent", "description": "a memo"});
        let error = refusal(memory(bare, json!(["content"])));
        assert!(error.contains("memory.memo") && error.contains("\"content\""), "{error}");
    }

    /// `memo`, declaring `withdrawable` as `declared`.
    fn withdrawable(declared: Value) -> Result<CellManifest> {
        memory(json!({"verb": "memory.memo", "side_effect": "non_idempotent", "description": "a memo",
            "withdrawable": declared}), json!([]))
    }

    #[test]
    fn an_operation_declares_its_calls_withdrawable_by_a_boolean_and_only_so() {
        assert!(withdrawable(json!(true)).expect("a boolean loads").operations[0].withdrawable);
        assert!(!withdrawable(json!(false)).expect("a boolean loads").operations[0].withdrawable);
        let bare = memory(json!({"verb": "memory.memo", "side_effect": "non_idempotent", "description": "a memo"}), json!([]));
        assert!(!bare.expect("loads").operations[0].withdrawable, "an operation that says nothing is not withdrawable");
        refusal(withdrawable(json!("yes")));
    }
}
```

### A withdrawable operation

An operation's `withdrawable` says its calls can be withdrawn and erased:
each call's rows are sealed under a key of its own, and withdrawing the
call destroys the key (`x0k:implementation/platform/runtime-sealed-calls`).
It is a boolean, false when absent, and any other value does not load. A
host that seals no calls incarnates no cell that declares one, and storage
dispatch, which records a call verbatim, refuses such a cell by name
(`x0k:implementation/malleable-runtime/withdrawable-calls`). The test sits
with the never-journaled ones above.

### Who may ask an operation

An operation's `callers` key names its caller class: who may ask the verb.
The class has four values, and each answers one question about a call.

- `model`: any caller the host admits, a model among them. A verb that
  names no `callers` is in this class, so every operation that names none
  behaves as it did before the key had a type.
- `adapter`: a harness adapter, such as x0k-hook capturing a turn. A model
  never asks it.
- `person`: the owner acting, shown by a presence the host's verifier said
  yes to (`x0k:implementation/malleable-runtime/dispatch-presence`).
- `any`: every caller `model` admits, and the execution host's dialable
  endpoint besides (`x0k:implementation/malleable-runtime/cell-cogs`,
  `asked_dialed`).

Say servitor's memory cell declares `memory.sync_turn` `adapter`. x0k-hook
hands it a turn through a face socket, and the host admits that. A model
that holds the memory cell's MCP face does not see the verb listed, and its
call through x0kd's composite MCP tool is refused by name.

The manifest states the class, and two readers act on it. The face
generator lists a verb on an MCP face only when its class admits a model
(`x0k:implementation/malleable-runtime/cell-faces`). The dispatch host
refuses a call from outside the class
(`x0k:implementation/malleable-runtime/cell-dispatch`, "Who asked"). So the
manifest holds what each class means for a model, and the host holds which
channel and stamp each class admits. This is a caller class, not the
side-effect class `side_effect` names: one says who may ask, the other what
a call may do.

The class is typed, so a manifest that names a fifth class does not load.
The refusal names the value and the four classes. A host that reads a
manifest it has not loaded through this crate, as the dispatch door and the
dialable endpoint do, reads one verb's class through `CallerClass::of_verb`.
That reader refuses the same values and gives a verb that names no class,
or that no operation describes, the class `model`.

<a name="chunk-caller-class"></a><sub>[`src/cell_manifest.rs`](../../crates/x0k-cell-manifest/src/cell_manifest.rs) · `#caller-class`</sub>

```rust {#caller-class file="src/cell_manifest.rs"}

/// Who may ask an operation: the one meaning of a manifest operation's
/// `callers` key. Absent means [`CallerClass::Model`].
#[derive(Debug, Clone, Copy, Default, PartialEq, Eq, Deserialize, serde::Serialize)]
#[serde(rename_all = "snake_case")]
pub enum CallerClass {
    /// Any caller the host admits, a model among them.
    #[default]
    Model,
    /// A harness adapter, such as x0k-hook; never a model.
    Adapter,
    /// The owner acting, shown by a verified presence.
    Person,
    /// Every caller `Model` admits, and the dialable endpoint besides.
    Any,
}

/// The part of a manifest one verb's caller class is read from.
#[derive(Deserialize)]
struct DeclaredCallers {
    #[serde(default)]
    operations: Vec<OperationCallers>,
}

#[derive(Deserialize)]
struct OperationCallers {
    verb: String,
    #[serde(default)]
    callers: CallerClass,
}

impl CallerClass {
    /// Whether a model may ask a verb of this class, so an MCP face lists it.
    pub fn admits_model(self) -> bool {
        matches!(self, CallerClass::Model | CallerClass::Any)
    }

    /// The caller class the raw manifest `manifest` declares for `verb`:
    /// `model` when no operation describes the verb or it names none.
    pub fn of_verb(manifest: &Value, verb: &str) -> Result<CallerClass> {
        let declared = DeclaredCallers::deserialize(manifest).context("a manifest operation's callers")?;
        Ok(declared.operations.into_iter().find(|operation| operation.verb == verb)
            .map_or_else(CallerClass::default, |operation| operation.callers))
    }
}
```

The tests read the memory cell's `memo`. Each of the four classes loads and
reads back as declared. An operation that names none reads `model`, and
`of_verb` agrees for it and for a verb no operation describes. A fifth
class, `admin`, is refused at load and by `of_verb`, and the refusal names
it and the four classes. Only `model` and `any` admit a model.

<a name="chunk-test-caller-class"></a><sub>[`src/cell_manifest.rs`](../../crates/x0k-cell-manifest/src/cell_manifest.rs) · `#test-caller-class`</sub>

```rust {#test-caller-class file="src/cell_manifest.rs"}
#[cfg(test)]
mod caller_class_tests {
    use super::*;
    use serde_json::json;

    /// The memory cell with `memo` alone, naming `callers` when given.
    fn memory(callers: Option<&str>) -> Value {
        let mut memo = json!({"verb": "memory.memo", "side_effect": "non_idempotent", "description": "a memo"});
        if let Some(callers) = callers {
            memo["callers"] = json!(callers);
        }
        json!({
            "view": "memory",
            "binding": {"slot": "memory.surface", "surface": {"kind": "seed", "name": "memory"}, "source": {},
                "intents": [{"kind": "memory.memo", "action": {"action": "fold"}}]},
            "operations": [memo]
        })
    }

    #[test]
    fn each_class_loads_as_declared_and_none_named_is_model() {
        for (named, class) in [("model", CallerClass::Model), ("adapter", CallerClass::Adapter),
            ("person", CallerClass::Person), ("any", CallerClass::Any)] {
            let manifest = parse_manifest_value(memory(Some(named))).expect("a named class loads");
            assert_eq!(manifest.operations[0].callers, class, "{named}");
            assert_eq!(CallerClass::of_verb(&memory(Some(named)), "memory.memo").unwrap(), class, "{named}");
        }
        let bare = parse_manifest_value(memory(None)).expect("an operation naming no class loads");
        assert_eq!(bare.operations[0].callers, CallerClass::Model);
        assert_eq!(CallerClass::of_verb(&memory(None), "memory.memo").unwrap(), CallerClass::Model);
        assert_eq!(CallerClass::of_verb(&memory(Some("adapter")), "memory.recall").unwrap(), CallerClass::Model,
            "a verb no operation describes is model");
    }

    #[test]
    fn a_class_that_is_none_of_the_four_is_refused_at_load_by_name() {
        let refusals = [
            format!("{:#}", parse_manifest_value(memory(Some("admin"))).expect_err("a fifth class does not load")),
            format!("{:#}", CallerClass::of_verb(&memory(Some("admin")), "memory.memo").expect_err("nor is it read")),
        ];
        for refusal in refusals {
            for named in ["admin", "model", "adapter", "person", "any"] {
                assert!(refusal.contains(named), "the refusal names {named}: {refusal}");
            }
        }
    }

    #[test]
    fn only_model_and_any_admit_a_model() {
        let admitted: Vec<CallerClass> = [CallerClass::Model, CallerClass::Adapter, CallerClass::Person, CallerClass::Any]
            .into_iter().filter(|class| class.admits_model()).collect();
        assert_eq!(admitted, [CallerClass::Model, CallerClass::Any]);
    }
}
```

### A read program and its input

Interface status: ACCEPTED (intent 2cbfc624's interface child), accepted
by the operator on 2026-11-20.

A domain cell's view is answered by its **read program**
(`domain-cells-and-view-primitives` §1): a query from what the cell reads
to the primitive IR the engine draws. The manifest names the program and
says what it reads, so a host takes both from the cell (§4, §7: "the
runtime is one manifest line"). `read_program` holds
two things, and the kind of its answer (`answer`, accepted below):

- `bodies`, its bodies in preference order (accepted below, "`bodies` in
  place of one body"), at least one, each `{runtime, module, entry}`. A
  host runs the first body whose runtime it carries
  (`DeclaredReadProgram::body_for`), and runs none when it carries none
  of them.
  - `runtime` `wasm-value`: a WebAssembly value program
    (`malleable-runtime/wasm-value-runtime`), canonical CBOR in and out,
    no imports; `module` is the body's crate, a directory under the
    cell's own, and `entry` the export a host calls.
  - `runtime` `plan-value`: a pinned PLAN body; `module` names a seed
    under the cell's `programs/by-name/` (`<module>.seed`), and the call
    is `{entry, body}` in and `Done(value)` out, as `cell_dispatch`'s
    declared programs are called: `body` is the same gathered Datum map
    a `wasm-value` body is given, and `value` is an answer of the
    declared kind, byte for byte the one the program's other bodies
    answer. No host runs one yet (intent 840fed91 holds the native host
    and the body parity test).
  - Which hosts choose by `body_for` today: the still (`scene_still`,
    which carries `wasm-value`). The web page loads the gate view's
    module and entry by a path and name of its own and reads only the
    input from the manifest.
- `input`, the program's input declared as data: a record whose every key
  names one **gathering**, which a host resolves over the world it draws
  and the regions its canvas holds (`entity-graph/world-spec/read-input`).
  A gathering that finds nothing leaves its key out, and the program reads
  the part as absent.

The gatherings are a closed vocabulary of narrow queries over the world a
host draws and the regions its store holds, each with one shape. None
names a domain or reads a layout: the cell's own words (a lens's key, a
reading's key, a path into its world, a region's focal) are parameters,
and what the cell makes of the facts is its program's rule.

| `gather` | parameters | the part |
|---|---|---|
| `clock` | none | the time the view is read at, ms since the epoch, an integer |
| `readings` | `key`, optional `is` | by region, every member whose properties hold text at `key`, one of the texts `is` lists where it is given, each its properties |
| `world` | `path` | the world's fact at `path`, as the world's JSON spells it; only the path is read |
| `members` | `region`, `prefix`, optional `fields` | the members of the region held at `region` whose uri starts with `prefix`, in the region's order, each its `uri` and `label`; where `fields` names any, also `fields`, a record keyed by name of each property it names that the member holds. A `prefix` `{"focus": band}` gathers the own members (uri followed by `#` or `/`) of the member whose room stands open in `band`, and nothing while none stands open there |
| `rows` | `lens`, `prefix_at` | the first source whose lens declares `lens` and whose first focal region is held: that region's members under the prefix the lens spells at `prefix_at`, each as the engine's row primitive reads it (`label`, `role`, `rank`, `parent`, `state`, `readings`) |
| `record` | `parts` | a record of parts, each key a gathering of its own; it finds nothing when none of its parts finds anything |
| `field` | `name` | the view field `name` binds, as the view holds it; nothing where the view does not bind it |
| `focus` | `band` | the uri of the member whose room stands open in the band `band`, a text; nothing where no room stands open there, or the host keeps no rooms |

`field` is this interface's ACCEPTED amendment (intent c8f07f32),
accepted by the operator on 2026-11-20: a
program reads a bound view field (a page's parameter, an excerpt's named
part) whole, not only through a watch's `$field` argument. It reads no
world, so a world-free program may gather it. The gatherer's entries
that take view fields (`gather_watched`, `gather_view`) gather it; those
that take none (`gather`, `gather_spelled`) find nothing there, and the
key is left out, as for any field the view does not bind. A cell's
`read_program` states no view fields of its own, so the reader cannot
tell at declaration that its host will hand it none, and admits `field`
there.

**A read program reads which room stands open.** `focus` is ACCEPTED
(intent f337032a), accepted by the operator on 2026-11-21. It is
`domain-cells-and-view-primitives` §3's "view state the domain reads
(which member stands open) is one more input": a program that answers a
member's room answers the open one's alone, so its cost does not grow
with the members it could open. The part is the uri the host's renderer
holds open in `band` (`RoomFocus::open_in`, `entity-graph/engine/room-focus`),
as text. It reads no world, so a world-free program may gather it. The
gatherer finds nothing for it in every entry that gathers over a world or
a view's fields; the host's open rooms are composed onto the gathered
input by one more step (`read_input::focused`), so a host adds them
around whichever entry it gathers with. Each host that runs programs
hands its open rooms, and re-gathers when a room opens or closes: the
answer holding the open room comes one gather after the click, and the
frame of the click opens no room. `focus` binds no `$field` and opens
or closes no watch.

**A members gathering under the open room.** A `members` gathering's
`prefix` `{"focus": band}` is ACCEPTED (intent 10a7a22b), an amendment
beside `focus {band}`, accepted by the operator on 2026-11-22. Its prefix
names the member whose room stands open in `band`, as `focus` reads it,
and the gathering holds that member's own members, those whose uri is
its uri followed by `#` or `/` (a design's Brief under the open design),
and none of the others': not the open member itself, nor one whose name
only begins with the open one's.
Its input then grows with the one room open, not with every member the
band could open. It gathers nothing while no room stands open in that
band, or the host keeps no rooms, and its key is left out. It reads a
world's region, so a world-free program may not gather it. Like `focus`,
the gatherer finds nothing for it in every entry, and the step that
composes the open rooms on (`read_input::focused`) gathers it, over the
regions the input was gathered from. A prefix record holding a key
other than `focus` is refused naming that key, one holding `focus` twice
is refused as a duplicate, and one holding none is refused as missing
`focus`.

A `path` is a list of steps from the world's top. A text step is a
record's field. A step `{"find": [...], "is": "..."}` stands on a list
and takes its first element at which the relative path `find` reaches a
value, a text equal to `is` where `is` is given. A step `{"each": "..."}`
stands on a list and reads every element at that field and on along the
rest of the path, leaving out an element it reaches nothing at, so a
program is handed one field of each element rather than the whole; with
`"prefix": "..."` it reads only the elements whose field is a text
starting with it. A path that reaches nothing, or reaches null, finds
nothing. A step record holding a key other than `find`, `is`, `each` and
`prefix` is refused naming that key; one holding both `find` and `each`,
`is` beside `each` or `prefix` beside `find` is refused saying so; and
one holding neither `find` nor `each` is refused as missing `find`.

`members {fields}`: interface status of this part: ACCEPTED (intent
0fe5c814), an amendment, accepted by the operator on 2026-11-20. A program reads a member's
properties together with its uri where the uri carries a key the
properties do not: a source's word about a seat
(`x0k:source/seat/<name>`, its `value` and `holding`), a seat's call or
message. `readings {key}` hands properties without the uri, and
`members` without `fields` the uri without the properties. A field the
member does not hold is left out of its `fields`, and a member holding
none of them carries an empty one; a member whose properties are not a
record holds no field. A manifest that names no `fields`, or an empty
list, gathers each member its `uri` and `label` alone. The `each` of a
`cell_watch` takes no `fields`: it binds a watch per member by uri. The
watch's own `fields` (PROPOSED, "A watch's rows narrowed to their
fields") names what its rows keep.

`readings {is}` and `each {prefix}` are this interface's ACCEPTED
amendment (intent 52deae07, the operator's P4 O2 default), accepted by
the operator on 2026-11-20: a program
whose rows carry no lens reads them through `readings`, and narrowing
there keeps its input to the values its rule reads. A manifest that
names neither gathers what it gathered before. Weir's names the four
reading ids its gate reads and its carried prefix ("Weir's gate view",
`weir/gate-view`).

The gatherings check no more of what they hand over than the table says:
a world fact is handed on as the world spells it, and the program reads
it under its own pinned shape and refuses what does not read. `record`
is structure only: it lets a program read its facts in the shape it
pins, so a part's refusal names the place the program reads it at.

The declaration keeps the program's input narrow: a host hands it what it
names and nothing of the world besides, so the module never decodes a
whole world or lays one out. It bounds what kind of thing is gathered,
not how much (the gate view's input sizes are in `weir/gate-view`). An
input past the value runtime's byte limit is refused by the runtime, and
the host keeps the answer it holds.

A manifest spelling a runtime, a gathering or a parameter this reader does
not know is refused whole, naming it: a host never runs a program on an
input it would gather only in part. Two parts under one key are not
refused; the last one spelled stands. `read_program_of` reads the
declaration alone out of a manifest's text, for a host (the web page)
that needs nothing else of the manifest.

One host reads `module`: the shell's canvas (`x0k-ui-widgets`,
`widgets::read_mount`), which carries `wasm-value` and takes its body by
`body_for`, finds that body's crate under the cell's directory and
runs the module built from it, named for its library, where a wasm32
build of it stands beside the shell's config or in the checkout's
target; where none does, it runs no program. The build makes
the module by its crate's name (`tools/build-web-renderer`), and the web
page loads it by its file's path and names its entry itself; the still
takes the module's path on its command line. The still and the shell's
canvas take their `wasm-value` body's entry and the input from the
manifest, and the page takes the input.

**Which cell's program a view runs.** A view
mounts one read program per cell that answers its registers, never one
program for the whole view. The world, not the manifest, says which cell
answers which register: its bands' `answered_by` (`layers.bands.answered_by`) lists
`{register, cell}`, `cell` named as a roster files the cell's manifest
(`<config>/shell-views/<cell>.json`) and as a `cell_watch` names it
(`entity-graph/engine/bands`, "Which cell answers each register").
A host mounts the program each named cell's manifest declares, with that
manifest's own gatherings, and calls it when what it gathers changes,
not when another cell's data does. Each register owns its region; where
two cells' answers stand the same member, the answer of the cell bound to
the register owning it stands and the other refers to it
(`entity-graph/engine/read-answer`, "One answer of several cells'"). So
nothing in a manifest names a world, and several cells may each declare
a program a host runs beside the others. The shell's canvas calls each
this way, once per change, in its sources' reader; the still calls the
one program its command line names for the registers the world binds
to that manifest's cell, once per change, and hands its renderer the
answer; the web page still
runs the gate view's module alone.

#### Accepted with `x0k:architecture/host-maintained-views`

Interface status of this part: ACCEPTED, with
`x0k:architecture/host-maintained-views` §12. The reader below admits
`cell_watch` and `answer` (intent c537661c) and `bodies` with
`plan-value` declared (intent 840fed91), and the one gatherer
resolves a watch over the answers a host holds
(`entity-graph/world-spec/read-input`, "Cell watches"). The intent
routes are not built: no reader admits them, and a `routes` key inside
`read_program` is refused by name.

The read-program side owns the gatherer, this vocabulary, `ReadRuntime`, the
`bodies` declaration and the manifest's route declaration. Runtime-core owns
the watch that serves `cell_watch`, the drawing host's watch client, the
call path for routes, the PLAN read runtime and runtime parity.

- **A gathering `cell_watch`**, spelled `{"gather": "cell_watch", "cell": …,
  "verb": …, "args": {…}}`: the last complete answer of a cell's read verb
  with its arguments, gathered as `{rows, status, area}`. `rows` is a
  canonical CBOR Datum of rows in key order; `status` is `loading`,
  `current`, `degraded` with since when, or `ended` with why; `area` is the
  area the answer covers. The arguments are the verb's own, so narrowing
  (`is`, `prefix`, a filter) and a page (the rows after a key) are the
  verb's. An argument may bind `$field`, a value of the view's own
  parameters or selection; `$$` spells a literal `$`. A watch with no answer
  yet leaves its key out.
- **The gatherer stays synchronous and pure.** Its inputs become the
  declaration, the world, the held regions, the time, the held answers of
  the view's watches, and the view's parameters and selection. The host that
  draws the view holds each `cell_watch` as a watch, opened under the viewing
  person's grant, and hands the gatherer only its last complete answer,
  never a partial set of pages. The host counts a `cell_watch` as a data
  change when its watermark differs from the one the program last ran over,
  beside the store generation. The host's profile carries the watch over
  x0k's operation wire, `debug_net` or a recorded fixture; the manifest never
  names one.
- **`bodies` in place of one body.** A read program declares `bodies:
  [{runtime, module, entry}, …]` in preference order, and a drawing host
  runs the first body whose runtime it carries. `plan-value` joins
  `wasm-value`: a pinned PLAN body applied to the same gathered Datum map,
  answering the same IR, under the same value limit. PLAN is the reference
  body; a program that declares both carries a byte-identical parity test per
  body pair, run natively, and a browser runs only a body that passed it. A
  body that asks for an effect fails with `effect_refused`, and a body over
  its budget is degraded with `over_budget` and never falls back to another
  body. Which PLAN step bound matches the value runtime's fuel, and what
  bounds a body in a browser, which has no fuel, is open
  (`open-question:host-maintained-views-step-bound-equivalence`).
- **An answer kind.** A read program declares `answer` from a closed set:
  `ir`, a drawing as today, `document`, a page surface (`{kind: page}`), or
  `params`, a guest surface's input: a map of the guest's params by name
  that the host hands the guest as its `payload.params`, a text value as
  it is and any other value as its JSON spelling, the shape the guest
  pins. A
  host refuses an answer whose kind differs from the declaration and keeps
  the last answer. A `document` answer is the document model's existing node
  tree, whose shape the document cell owns and pins in its own interface
  (`x0k:implementation/document-model/model`, served by
  `x0k:implementation/malleable-runtime/document-edge`), with transclusion
  refs in exactly the agreed spelling (such as
  `x0k:session/<sid>/entry/<entry id>`), filled read-only through
  x0k-doc-page's excerpts under the viewer's grant. A page's selection, Ask
  and Comment anchor on blocks, as the document page's do, and need no hit
  regions. Everything else in this interface holds for every kind: the
  gatherer and vocabulary, the value limit and fuel, a run on a data change
  only, the last answer kept on a refusal or fault, deterministic bytes, and
  byte-identical canonical CBOR across bodies. An HTML string is not an
  answer.
- **Intent routes.** A view declares routes beside its IR, each from an
  action of a hit region (the hit regions of the IR amendment aaa8a35c) to
  `{cell, verb, args}`, where the arguments are literals or `$field` view
  parameters, never row data. A route is an operation call with a request id
  as its call id, never a watch and never answered by the read program.

The operator-approved changes to this interface (`readings {is}` and
the path step `each {prefix}`, now above as its accepted amendment; a world binding
each register to its answering cell, one mount per cell, now above in
"Which cell's program a view runs") and
the open items above are unchanged by these additions. Members with their
incident predicates, one call per page (portals stage 3), is not decided.

<a name="chunk-read-program"></a><sub>[`src/read_program.rs`](../../crates/x0k-cell-manifest/src/read_program.rs) · `#read-program`</sub>

```rust {#read-program file="src/read_program.rs"}
//! A cell's read program as its manifest declares it: its bodies (each a
//! runtime, a module under the cell and an entry), the kind of its
//! answer, and the input a host gathers for it,
//! as data. Literate source:
//! `corpora/x0k/implementation/platform/cell-manifest.md`, "A read program
//! and its input".

use std::collections::BTreeMap;

use serde::Deserialize;

/// The program that answers a cell's view, as its manifest names it.
#[derive(Debug, Clone, PartialEq, Deserialize)]
#[serde(deny_unknown_fields)]
pub struct DeclaredReadProgram {
    /// Its bodies in preference order, at least one.
    #[serde(deserialize_with = "at_least_one")]
    pub bodies: Vec<DeclaredBody>,
    /// What its answers are, which the manifest declares.
    pub answer: AnswerKind,
    /// The input, by key: what a host gathers into each.
    pub input: BTreeMap<String, DeclaredGathering>,
}

/// The kind of value a read program answers, which a host holds each
/// answer to.
#[derive(Debug, Clone, Copy, PartialEq, Eq, Deserialize)]
#[serde(rename_all = "snake_case")]
pub enum AnswerKind {
    /// A drawing: the primitive IR.
    Ir,
    /// A page surface: the document model's node tree.
    Document,
    /// A guest surface's input: a map of its params by name, handed to the
    /// guest as its `payload.params`.
    Params,
}

/// One body of a read program: the runtime it runs on, its module and
/// its entry.
#[derive(Debug, Clone, PartialEq, Eq, Deserialize)]
#[serde(deny_unknown_fields)]
pub struct DeclaredBody {
    /// The runtime it runs on, which a host carries or does not.
    pub runtime: ReadRuntime,
    /// For `wasm-value`, the body's crate, a directory under the cell's;
    /// for `plan-value`, the seed `programs/by-name/<module>.seed` under it.
    pub module: String,
    /// The export a host calls, or the PLAN body's entry.
    pub entry: String,
}

impl DeclaredReadProgram {
    /// The first body whose runtime `carries` holds: the one a host that
    /// carries those runtimes runs; none when it carries none of them.
    pub fn body_for(&self, carries: &[ReadRuntime]) -> Option<&DeclaredBody> {
        self.bodies.iter().find(|body| carries.contains(&body.runtime))
    }
}

/// `bodies` read as a list holding at least one body.
fn at_least_one<'de, D: serde::Deserializer<'de>>(deserializer: D) -> Result<Vec<DeclaredBody>, D::Error> {
    let bodies = Vec::<DeclaredBody>::deserialize(deserializer)?;
    if bodies.is_empty() {
        return Err(serde::de::Error::invalid_length(0, &"at least one body"));
    }
    Ok(bodies)
}

/// A watch's `fields`, where it is spelled, read as a list naming at
/// least one field; a watch keeping its rows whole names none.
fn at_least_one_field<'de, D: serde::Deserializer<'de>>(deserializer: D) -> Result<Vec<String>, D::Error> {
    let fields = Vec::<String>::deserialize(deserializer)?;
    if fields.is_empty() {
        return Err(serde::de::Error::invalid_length(0, &"at least one field; a watch keeping its rows whole names no fields"));
    }
    Ok(fields)
}

/// A non-empty field name on a row lookup.
fn non_empty_key<'de, D: serde::Deserializer<'de>>(deserializer: D) -> Result<String, D::Error> {
    let key = String::deserialize(deserializer)?;
    if key.is_empty() {
        return Err(serde::de::Error::invalid_length(0, &"a non-empty key field name"));
    }
    Ok(key)
}

/// Narrowing a watch's held rows to the one row whose `key` field equals `is`
/// (bound with the same `$field` / `$$` rule as watch arguments).
#[derive(Debug, Clone, PartialEq, Deserialize)]
#[serde(deny_unknown_fields)]
pub struct RowLookup {
    #[serde(deserialize_with = "non_empty_key")]
    pub key: String,
    pub is: serde_json::Value,
}

/// The runtime a read program's body runs on.
#[derive(Debug, Clone, Copy, PartialEq, Eq, Deserialize)]
pub enum ReadRuntime {
    /// A WebAssembly value or cog program: pure `Datum -> Datum`, no imports.
    #[serde(rename = "wasm-value")]
    WasmValue,
    /// A pinned PLAN body applied to the gathered input, answering
    /// `Done(value)`.
    #[serde(rename = "plan-value")]
    PlanValue,
    /// A frozen native Rust projector registered with the host via
    /// `x0k_runtime::NativeAdapter`, overridable at runtime by a dynamic body.
    #[serde(rename = "native")]
    Native,
}

/// One part of a read program's input: what a host gathers into its key.
#[derive(Debug, Clone, PartialEq, Deserialize)]
#[serde(tag = "gather", rename_all = "snake_case", deny_unknown_fields)]
pub enum DeclaredGathering {
    /// The time the view is read at, ms since the epoch.
    Clock {},
    /// By region, every member whose properties hold text at `key`, one
    /// of `is` where given, each its properties.
    Readings {
        key: String,
        #[serde(default)]
        is: Option<Vec<String>>,
    },
    /// The world's fact at `path`, as the world spells it.
    World { path: Vec<WorldStep> },
    /// The members of the region held at `region` under `prefix`, each its
    /// uri and label, and the properties `fields` names that it holds.
    Members {
        region: String,
        prefix: MembersPrefix,
        #[serde(default)]
        fields: Vec<String>,
    },
    /// The first source whose lens declares `lens`: the rows under the
    /// prefix the lens spells at `prefix_at`.
    Rows { lens: String, prefix_at: String },
    /// A record of parts, each gathered by its own declaration.
    Record { parts: BTreeMap<String, DeclaredGathering> },
    /// The view field `name` binds, as the view holds it.
    Field { name: String },
    /// The uri of the member whose room stands open in `band`, as the
    /// host's renderer keeps it ("A read program reads which room stands
    /// open").
    Focus { band: String },
    /// The last complete answer of `cell`'s read verb `verb` called with
    /// `args`, the verb's own; a text argument `$field` binds the view's
    /// field, and `$$` spells a literal `$`. With `each`, one watch per
    /// member it gathers, keyed by the member's uri ("A watch per member").
    /// Where `fields` names any, each row that is a record keeps only the
    /// fields it names ("A watch's rows narrowed to their fields"). Where
    /// `row` is named, only the row whose `key` field equals `is` is
    /// gathered ("A watch narrowed to one row by key").
    CellWatch {
        cell: String,
        verb: String,
        #[serde(default, skip_serializing_if = "Option::is_none")]
        node: Option<String>,
        #[serde(default)]
        args: BTreeMap<String, serde_json::Value>,
        #[serde(default)]
        each: Option<EachOf>,
        #[serde(default, deserialize_with = "at_least_one_field")]
        fields: Vec<String>,
        #[serde(default)]
        row: Option<RowLookup>,
    },
}

/// One step of a path into the world: a record's field, the first element
/// of a list that holds a value at `find` (equal to `is` where given), or
/// every element's field.
#[derive(Debug, Clone, PartialEq)]
pub enum WorldStep {
    Field(String),
    Find(FindStep),
    Each(EachStep),
}

/// Each element of a list, read at its field `each` and on along the rest
/// of the path; an element the rest reaches nothing at is left out, and
/// where `prefix` is given, so is one whose field is not a text starting
/// with it.
#[derive(Debug, Clone, PartialEq)]
pub struct EachStep {
    pub each: String,
    pub prefix: Option<String>,
}

/// The first element of a list at which `find` reaches a value, a text
/// equal to `is` where `is` is given.
#[derive(Debug, Clone, PartialEq)]
pub struct FindStep {
    pub find: Vec<String>,
    pub is: Option<String>,
}

/// Where the uris a `members` gathering gathers start: a text, or the uri
/// of the member whose room stands open in the band `focus` names ("A
/// members gathering under the open room").
#[derive(Debug, Clone, PartialEq, Eq)]
pub enum MembersPrefix {
    Text(String),
    Focus { band: String },
}

/// The keys a prefix record may hold.
const PREFIX_KEYS: &[&str] = &["focus"];

impl<'de> Deserialize<'de> for MembersPrefix {
    fn deserialize<D: serde::Deserializer<'de>>(deserializer: D) -> Result<Self, D::Error> {
        deserializer.deserialize_any(PrefixVisitor)
    }
}

/// Reads a `members` prefix: a text is itself; a record holds `focus`, a
/// band's name, and a key it does not know is refused by name.
struct PrefixVisitor;

impl<'de> serde::de::Visitor<'de> for PrefixVisitor {
    type Value = MembersPrefix;

    fn expecting(&self, f: &mut std::fmt::Formatter) -> std::fmt::Result {
        f.write_str("a members prefix: a text, or a record naming the band whose open room it is")
    }

    fn visit_str<E: serde::de::Error>(self, prefix: &str) -> Result<MembersPrefix, E> {
        Ok(MembersPrefix::Text(prefix.to_owned()))
    }

    fn visit_map<A: serde::de::MapAccess<'de>>(self, mut map: A) -> Result<MembersPrefix, A::Error> {
        let mut band = None;
        while let Some(key) = map.next_key::<String>()? {
            match key.as_str() {
                "focus" if band.is_some() => return Err(serde::de::Error::duplicate_field("focus")),
                "focus" => band = Some(map.next_value::<String>()?),
                _ => return Err(serde::de::Error::unknown_field(&key, PREFIX_KEYS)),
            }
        }
        band.map(|band| MembersPrefix::Focus { band }).ok_or_else(|| serde::de::Error::missing_field("focus"))
    }
}

/// The keys a step record may hold.
const STEP_KEYS: &[&str] = &["find", "is", "each", "prefix"];

impl<'de> Deserialize<'de> for WorldStep {
    fn deserialize<D: serde::Deserializer<'de>>(deserializer: D) -> Result<Self, D::Error> {
        deserializer.deserialize_any(StepVisitor)
    }
}

/// Reads a path step: a text is a field; a record is a find or an each,
/// and a key it does not know is refused by name.
struct StepVisitor;

impl<'de> serde::de::Visitor<'de> for StepVisitor {
    type Value = WorldStep;

    fn expecting(&self, f: &mut std::fmt::Formatter) -> std::fmt::Result {
        f.write_str("a path step: a field's name, a find record or an each record")
    }

    fn visit_str<E: serde::de::Error>(self, field: &str) -> Result<WorldStep, E> {
        Ok(WorldStep::Field(field.to_owned()))
    }

    fn visit_map<A: serde::de::MapAccess<'de>>(self, mut map: A) -> Result<WorldStep, A::Error> {
        let (mut find, mut is, mut each, mut prefix) = (None, None, None, None);
        while let Some(key) = map.next_key::<String>()? {
            match key.as_str() {
                "find" => find = Some(map.next_value::<Vec<String>>()?),
                "is" => is = Some(map.next_value::<String>()?),
                "each" => each = Some(map.next_value::<String>()?),
                "prefix" => prefix = Some(map.next_value::<String>()?),
                _ => return Err(serde::de::Error::unknown_field(&key, STEP_KEYS)),
            }
        }
        match (find, is, each, prefix) {
            (Some(find), is, None, None) => Ok(WorldStep::Find(FindStep { find, is })),
            (None, None, Some(each), prefix) => Ok(WorldStep::Each(EachStep { each, prefix })),
            (Some(_), _, Some(_), _) => Err(serde::de::Error::custom("a path step holds `find` or `each`, not both")),
            (None, Some(_), Some(_), _) => Err(serde::de::Error::custom("a path step's `is` stands with `find`, not `each`")),
            (Some(_), _, None, Some(_)) => Err(serde::de::Error::custom("a path step's `prefix` stands with `each`, not `find`")),
            (None, _, None, _) => Err(serde::de::Error::missing_field("find")),
        }
    }
}

/// The read program the manifest text `manifest_json` declares, reading
/// nothing else of it; none where it declares none.
pub fn read_program_of(manifest_json: &str) -> Result<Option<DeclaredReadProgram>, serde_json::Error> {
    #[derive(Deserialize)]
    struct Declares {
        #[serde(default)]
        read_program: Option<DeclaredReadProgram>,
    }
    serde_json::from_str::<Declares>(manifest_json).map(|declares| declares.read_program)
}
```

The reader's conformance: every gathering reads from its spelling, and an
unknown runtime, gathering or parameter is refused by name, inside a
record as at the top; a path step record holding a key it does not know,
or both `find` and `each`, or `prefix` beside `find`, is refused naming
it, and `is` is a key of `readings` only. A `cell_watch` reads its cell,
verb and arguments as spelled (and its `fields`, "A watch's rows
narrowed to their fields"), an `answer` is `ir`, `document` or `params`
and must be declared, and a watch's key it does not know and an answer kind it
does not know are refused by name. `bodies` holds at least one body, a
runtime it does not know is refused by name, and the one body's
`runtime`, `module` and `entry` spelled at the program's top are
refused as unknown keys; a host is served the first body whose runtime
it carries, so one carrying only `wasm-value` is served it after a
`plan-value` listed first. Every cell manifest that declares a read
program names, for each body, a module the cell holds (a crate for
`wasm-value`, a seed for `plan-value`), and Weir's serves its gate view
to a `wasm-value` host.

<a name="chunk-read-program-tests"></a><sub>[`src/read_program.rs`](../../crates/x0k-cell-manifest/src/read_program.rs) · `#read-program-tests`</sub>

```rust {#read-program-tests file="src/read_program.rs"}

#[cfg(test)]
mod tests {
    use super::*;
    #[cfg(feature = "x0k-checkout")]
    use std::path::PathBuf;

    fn declared(input: &str) -> Result<Option<DeclaredReadProgram>, serde_json::Error> {
        read_program_of(&format!(r#"{{"view": "v", "read_program": {{"bodies": [{{"runtime": "wasm-value", "module": "m", "entry": "e"}}], "answer": "ir", "input": {input}}}}}"#))
    }

    #[test]
    fn every_gathering_reads_from_its_spelling() {
        let program = declared(
            r#"{"t": {"gather": "clock"}, "r": {"gather": "readings", "key": "id"},
                "n": {"gather": "readings", "key": "id", "is": ["a.b", "c"]},
                "w": {"gather": "world", "path": ["a", {"find": ["id"], "is": "b"}, {"find": ["c", "d"]}, {"each": "uri"}, {"each": "uri", "prefix": "x0k:a/"}]},
                "m": {"gather": "members", "region": "x", "prefix": "x/"},
                "f": {"gather": "members", "region": "x", "prefix": "x/", "fields": ["value", "holding"]},
                "o": {"gather": "members", "region": "x", "prefix": {"focus": "b"}, "fields": ["value"]},
                "q": {"gather": "rows", "lens": "l", "prefix_at": "rows"},
                "p": {"gather": "record", "parts": {"t": {"gather": "clock"}}}}"#,
        )
        .expect("the declaration reads")
        .expect("it declares a program");
        assert_eq!(program.bodies, vec![DeclaredBody { runtime: ReadRuntime::WasmValue, module: "m".into(), entry: "e".into() }]);
        assert_eq!(program.input["t"], DeclaredGathering::Clock {});
        assert_eq!(program.input["r"], DeclaredGathering::Readings { key: "id".into(), is: None });
        assert_eq!(program.input["n"], DeclaredGathering::Readings { key: "id".into(), is: Some(vec!["a.b".into(), "c".into()]) });
        let find = |find: &[&str], is: Option<&str>| WorldStep::Find(FindStep { find: find.iter().map(|s| (*s).to_owned()).collect(), is: is.map(str::to_owned) });
        let each = |prefix: Option<&str>| WorldStep::Each(EachStep { each: "uri".into(), prefix: prefix.map(str::to_owned) });
        assert_eq!(program.input["w"], DeclaredGathering::World { path: vec![WorldStep::Field("a".into()), find(&["id"], Some("b")), find(&["c", "d"], None), each(None), each(Some("x0k:a/"))] });
        let text = MembersPrefix::Text("x/".into());
        assert_eq!(program.input["m"], DeclaredGathering::Members { region: "x".into(), prefix: text.clone(), fields: Vec::new() });
        assert_eq!(program.input["f"], DeclaredGathering::Members { region: "x".into(), prefix: text, fields: vec!["value".into(), "holding".into()] }, "the properties each member is gathered with, as named");
        assert_eq!(program.input["o"], DeclaredGathering::Members { region: "x".into(), prefix: MembersPrefix::Focus { band: "b".into() }, fields: vec!["value".into()] }, "a prefix taken from the room open in a band");
        assert_eq!(program.input["q"], DeclaredGathering::Rows { lens: "l".into(), prefix_at: "rows".into() });
        assert_eq!(program.input["p"], DeclaredGathering::Record { parts: BTreeMap::from([("t".to_owned(), DeclaredGathering::Clock {})]) });
        assert_eq!(program.answer, AnswerKind::Ir);
    }

    #[test]
    fn a_cell_watch_and_an_answer_kind_read_from_their_spelling() {
        let program = read_program_of(
            r#"{"read_program": {"bodies": [{"runtime": "wasm-value", "module": "m", "entry": "e"}], "answer": "document",
                "input": {"w": {"gather": "cell_watch", "cell": "sessions", "verb": "transcript", "args": {"target": "$seat", "price": "$$5", "limit": 20}},
                          "bare": {"gather": "cell_watch", "cell": "sessions", "verb": "seats"}}}}"#,
        )
        .expect("the declaration reads")
        .expect("it declares a program");
        assert_eq!(program.answer, AnswerKind::Document);
        let args = BTreeMap::from([("target".to_owned(), serde_json::json!("$seat")), ("price".to_owned(), serde_json::json!("$$5")), ("limit".to_owned(), serde_json::json!(20))]);
        assert_eq!(program.input["w"], DeclaredGathering::CellWatch { cell: "sessions".into(), verb: "transcript".into(), node: None, args, each: None, fields: Vec::new(), row: None }, "the verb's own arguments, held as spelled for the gatherer to bind");
        assert_eq!(program.input["bare"], DeclaredGathering::CellWatch { cell: "sessions".into(), verb: "seats".into(), node: None, args: BTreeMap::new(), each: None, fields: Vec::new(), row: None }, "a verb called with no arguments");
        assert_eq!(read_program_of(r#"{"read_program": {"bodies": [{"runtime": "wasm-value", "module": "m", "entry": "e"}], "answer": "ir", "input": {}}}"#).expect("reads").expect("declared").answer, AnswerKind::Ir);
        assert_eq!(read_program_of(r#"{"read_program": {"bodies": [{"runtime": "plan-value", "module": "m", "entry": "e"}], "answer": "params", "input": {}}}"#).expect("reads").expect("declared").answer, AnswerKind::Params, "a guest surface's input");
    }

    #[test]
    fn a_cell_watch_may_name_a_node_literal_or_bound_field() {
        let program = read_program_of(
            r#"{"read_program": {"bodies": [{"runtime": "plan-value", "module": "m", "entry": "e"}], "answer": "params",
                "input": {
                    "arca": {"gather": "cell_watch", "cell": "sessions", "verb": "sessions.sessions", "node": "arca"},
                    "bound": {"gather": "cell_watch", "cell": "sessions", "verb": "sessions.open", "node": "$node", "args": {"target": "$session"}}
                }}}"#,
        )
        .expect("the declaration reads")
        .expect("it declares a program");
        assert_eq!(
            program.input["arca"],
            DeclaredGathering::CellWatch {
                cell: "sessions".into(),
                verb: "sessions.sessions".into(),
                node: Some("arca".into()),
                args: BTreeMap::new(),
                each: None,
                fields: Vec::new(),
                row: None,
            }
        );
        assert_eq!(
            program.input["bound"],
            DeclaredGathering::CellWatch {
                cell: "sessions".into(),
                verb: "sessions.open".into(),
                node: Some("$node".into()),
                args: BTreeMap::from([("target".to_owned(), serde_json::json!("$session"))]),
                each: None,
                fields: Vec::new(),
                row: None,
            }
        );
    }

    #[test]
    fn an_unknown_runtime_gathering_or_parameter_is_refused_by_name() {
        let refused = |text: &str, names: &str| {
            let why = read_program_of(text).expect_err("refused").to_string();
            assert!(why.contains(names), "{why} names {names}");
        };
        refused(r#"{"read_program": {"bodies": [{"runtime": "plan", "module": "m", "entry": "e"}], "answer": "ir", "input": {}}}"#, "unknown variant `plan`");
        refused(r#"{"read_program": {"bodies": [{"runtime": "wasm-value", "module": "m", "entry": "e"}], "answer": "ir", "input": {"w": {"gather": "register"}}}}"#, "register");
        refused(r#"{"read_program": {"bodies": [{"runtime": "wasm-value", "module": "m", "entry": "e"}], "answer": "ir", "input": {"r": {"gather": "readings", "key": "id", "all": true}}}}"#, "all");
        refused(r#"{"read_program": {"bodies": [{"runtime": "wasm-value", "module": "m", "entry": "e"}], "answer": "ir", "input": {"t": {"gather": "clock", "key": "id"}}}}"#, "key");
        refused(r#"{"read_program": {"bodies": [{"runtime": "wasm-value", "module": "m", "entry": "e"}], "answer": "ir", "input": {"p": {"gather": "record", "parts": {"x": {"gather": "layout"}}}}}}"#, "layout");
        refused(r#"{"read_program": {"bodies": [{"runtime": "wasm-value", "module": "m", "entry": "e"}], "answer": "ir", "input": {"p": {"gather": "record", "parts": {"m": {"gather": "members", "region": "r", "prefix": "", "depth": 2}}}}}}"#, "depth");
        refused(r#"{"read_program": {"bodies": [{"runtime": "wasm-value", "module": "m", "entry": "e"}], "answer": "ir", "input": {"w": {"gather": "world", "path": [{"find": ["id"], "where": "x"}]}}}}"#, "`where`");
        refused(r#"{"read_program": {"bodies": [{"runtime": "wasm-value", "module": "m", "entry": "e"}], "answer": "ir", "input": {"p": {"gather": "record", "parts": {"w": {"gather": "world", "path": ["a", {"each": "uri", "deep": true}]}}}}}}"#, "`deep`");
        refused(r#"{"read_program": {"bodies": [{"runtime": "wasm-value", "module": "m", "entry": "e"}], "answer": "ir", "input": {"w": {"gather": "world", "path": [{"find": ["id"], "each": "uri"}]}}}}"#, "`find` or `each`");
        refused(r#"{"read_program": {"bodies": [{"runtime": "wasm-value", "module": "m", "entry": "e"}], "answer": "ir", "input": {"r": {"gather": "readings", "key": "id", "is": ["a"], "are": ["b"]}}}}"#, "unknown field `are`");
        refused(r#"{"read_program": {"bodies": [{"runtime": "wasm-value", "module": "m", "entry": "e"}], "answer": "ir", "input": {"w": {"gather": "world", "path": [{"each": "uri", "prefix": "x0k:", "suffix": "/"}]}}}}"#, "`suffix`");
        refused(r#"{"read_program": {"bodies": [{"runtime": "wasm-value", "module": "m", "entry": "e"}], "answer": "ir", "input": {"w": {"gather": "world", "path": [{"find": ["id"], "prefix": "x0k:"}]}}}}"#, "`prefix` stands with `each`");
        refused(r#"{"read_program": {"bodies": [{"runtime": "wasm-value", "module": "m", "entry": "e"}], "answer": "ir", "input": {"m": {"gather": "members", "region": "r", "prefix": "", "is": ["a"]}}}}"#, "unknown field `is`");
        refused(r#"{"read_program": {"bodies": [{"runtime": "wasm-value", "module": "m", "entry": "e"}], "answer": "ir", "input": {"m": {"gather": "members", "region": "r", "prefix": {"focus": "b", "under": "x"}}}}}"#, "unknown field `under`");
        refused(r#"{"read_program": {"bodies": [{"runtime": "wasm-value", "module": "m", "entry": "e"}], "answer": "ir", "input": {"m": {"gather": "members", "region": "r", "prefix": {}}}}}"#, "missing field `focus`");
        refused(r#"{"read_program": {"bodies": [{"runtime": "wasm-value", "module": "m", "entry": "e"}], "answer": "ir", "input": {"m": {"gather": "members", "region": "r", "prefix": {"focus": "a", "focus": "b"}}}}}"#, "duplicate field `focus`");
        refused(r#"{"read_program": {"bodies": [{"runtime": "wasm-value", "module": "m", "entry": "e"}], "answer": "ir", "input": {}, "fuel": 9}}"#, "fuel");
        refused(r#"{"read_program": {"bodies": [{"runtime": "wasm-value", "module": "m", "entry": "e"}], "answer": "page", "input": {}}}"#, "page");
        refused(r#"{"read_program": {"bodies": [{"runtime": "wasm-value", "module": "m", "entry": "e"}], "answer": "ir", "input": {"w": {"gather": "cell_watch", "cell": "c", "verb": "v", "transport": "debug_net"}}}}"#, "transport");
        refused(r#"{"read_program": {"bodies": [{"runtime": "wasm-value", "module": "m", "entry": "e"}], "answer": "ir", "input": {"w": {"gather": "cell_watch", "verb": "v"}}}}"#, "cell");
        refused(r#"{"read_program": {"runtime": "wasm-value", "module": "m", "entry": "e", "input": {}}}"#, "unknown field `runtime`");
        refused(r#"{"read_program": {"bodies": [], "answer": "ir", "input": {}}}"#, "at least one body");
        refused(r#"{"read_program": {"bodies": [{"runtime": "wasm-value", "module": "m", "entry": "e"}], "input": {}}}"#, "missing field `answer`");
        refused(r#"{"read_program": {"bodies": [{"runtime": "wasm-value", "module": "m", "entry": "e"}], "answer": "ir", "routes": [], "input": {}}}"#, "unknown field `routes`");
        refused(r#"{"read_program": {"bodies": [{"runtime": "wasm-value", "module": "m", "entry": "e", "fuel": 9}], "answer": "ir", "input": {}}}"#, "unknown field `fuel`");
        assert_eq!(read_program_of(r#"{"view": "v"}"#).expect("a manifest with no program reads"), None);
    }

    #[test]
    fn a_host_takes_the_first_body_whose_runtime_it_carries() {
        let program = read_program_of(
            r#"{"read_program": {"bodies": [{"runtime": "plan-value", "module": "weir-record", "entry": "gate_view"},
                                            {"runtime": "wasm-value", "module": "gate-view", "entry": "gate_view"}], "answer": "ir", "input": {}}}"#,
        )
        .expect("the declaration reads")
        .expect("it declares a program");
        let wasm = DeclaredBody { runtime: ReadRuntime::WasmValue, module: "gate-view".into(), entry: "gate_view".into() };
        let plan = DeclaredBody { runtime: ReadRuntime::PlanValue, module: "weir-record".into(), entry: "gate_view".into() };
        assert_eq!(program.body_for(&[ReadRuntime::WasmValue]), Some(&wasm), "a host carrying only wasm-value is served it, though plan-value is listed first");
        assert_eq!(program.body_for(&[ReadRuntime::WasmValue, ReadRuntime::PlanValue]), Some(&plan), "a host carrying both takes the first listed");
        assert_eq!(program.body_for(&[]), None, "a host carrying neither runs none");
    }

    #[cfg(feature = "x0k-checkout")]
    fn cells() -> PathBuf {
        let mut dir = PathBuf::from(std::env::var_os("CARGO_MANIFEST_DIR").expect("CARGO_MANIFEST_DIR"));
        while let Some(parent) = dir.parent() {
            let candidate = dir.join("substrate").join("cells");
            if candidate.is_dir() {
                return candidate;
            }
            dir = parent.to_path_buf();
        }
        PathBuf::from("substrate/cells")
    }

    #[cfg(feature = "x0k-checkout")]
    #[test]
    fn every_declared_body_names_a_module_its_cell_holds() {
        let mut declared = 0;
        for cell in std::fs::read_dir(cells()).expect("the cells").filter_map(|e| Some(e.ok()?.path())) {
            let Some(name) = cell.file_name().and_then(|n| n.to_str()).map(str::to_owned) else { continue };
            let Ok(text) = std::fs::read_to_string(cell.join(format!("{name}.json"))) else { continue };
            let Some(program) = read_program_of(&text).unwrap_or_else(|e| panic!("{name}: its read program reads: {e}")) else { continue };
            for body in &program.bodies {
                let module = match body.runtime {
                    ReadRuntime::WasmValue => cell.join(&body.module).join("Cargo.toml"),
                    ReadRuntime::PlanValue => cell.join("programs/by-name").join(format!("{}.seed", body.module)),
                    ReadRuntime::Native => continue,
                };
                assert!(module.is_file(), "{name}: its {:?} body's module {} is {}", body.runtime, body.module, module.display());
            }
            declared += 1;
        }
        assert!(declared >= 1, "a cell declares a read program");
    }

    #[cfg(feature = "x0k-checkout")]
    #[test]
    fn weir_declares_its_gate_view() {
        let text = std::fs::read_to_string(cells().join("weir-record/weir-record.json")).expect("Weir's manifest");
        let program = read_program_of(&text).expect("it reads").expect("it declares a read program");
        let body = program.body_for(&[ReadRuntime::WasmValue]).expect("a body a wasm-value host runs");
        assert_eq!((body.runtime, body.module.as_str(), body.entry.as_str()), (ReadRuntime::WasmValue, "gate-view", "gate_view"), "the gate view's wasm-value body is chosen");
        let manifest = crate::cell_manifest::parse_manifest_value(serde_json::from_str(&text).expect("JSON")).expect("the manifest reads as a cell");
        assert_eq!(manifest.read_program, Some(program), "the cell's manifest carries the same declaration");
    }
}
```

#### A view with no world

Interface status of this part: ACCEPTED (intent c8f07f32), an amendment
of the read-program interface, accepted by the operator on 2026-11-20. It
changes no clause accepted above.

A view may be drawn by a host that holds no world: a page view, whose
host holds no world spec and no regions, only the clock, the watches it
opens and its view fields. The program such a host runs is a
**world-free program**: one whose input gathers only `clock`,
`cell_watch` with no `each` ("A watch per member", below), `field` and
`focus` (ACCEPTED, above), at the top or in records of them. The answer kind does not decide this: a `document`
program drawn by a host that has a world gathers the whole vocabulary,
as an `ir` program does, through the one gatherer. A host takes
the declaration as one (`WorldFreeProgram::of`, or reading the program's
spelling as a `WorldFreeProgram`), and a declaration that gathers
`world`, `members`, `readings` or `rows`, or a `cell_watch` with `each`
(named `<key>.each`, as `members`), is refused there, at
declaration, naming the gathering and its key (dotted through the
records it stands in). A world-free host never gathers such a key, as
empty or otherwise, and never makes a world to gather it over. It gathers
through `gather_view` (`entity-graph/world-spec/read-input`, "A view with
no world"), whose input is the same canonical CBOR, under the same value
limit and the same key-left-out rule, as a world host's.

<a name="chunk-world-free-program"></a><sub>[`src/read_program.rs`](../../crates/x0k-cell-manifest/src/read_program.rs) · `#world-free-program`</sub>

```rust {#world-free-program file="src/read_program.rs"}

/// A read program a host runs with no world, such as a page view: one
/// whose input gathers only the clock, cell watches with no `each` and view fields, at
/// the top or in records of them. A host takes a declaration as one, which refuses a
/// world gathering by name, so a world-free host never meets one.
#[derive(Debug, Clone, PartialEq)]
pub struct WorldFreeProgram(DeclaredReadProgram);

impl WorldFreeProgram {
    /// `program`, when its input gathers no world; refused naming the
    /// first world gathering it declares, in key order, records walked.
    pub fn of(program: DeclaredReadProgram) -> Result<WorldFreeProgram, WorldGathering> {
        match world_gathering(&program.input, None) {
            Some(refused) => Err(refused),
            None => Ok(WorldFreeProgram(program)),
        }
    }

    /// The declaration.
    pub fn program(&self) -> &DeclaredReadProgram {
        &self.0
    }
}

impl<'de> Deserialize<'de> for WorldFreeProgram {
    fn deserialize<D: serde::Deserializer<'de>>(deserializer: D) -> Result<Self, D::Error> {
        WorldFreeProgram::of(DeclaredReadProgram::deserialize(deserializer)?).map_err(serde::de::Error::custom)
    }
}

/// A gathering that reads a world, declared by a program a host runs with
/// none: its key, dotted through the records it stands in, and the
/// gathering's name.
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct WorldGathering {
    pub key: String,
    pub gather: &'static str,
}

impl std::fmt::Display for WorldGathering {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        write!(f, "the input's `{}` gathers `{}`, which reads a world; a view with no world gathers only `clock`, `cell_watch` with no `each`, `field` and `focus`", self.key, self.gather)
    }
}

impl std::error::Error for WorldGathering {}

/// The first of `declared`, in key order with records walked, whose
/// gathering reads a world; `within` is the dotted key of the record it
/// stands in.
fn world_gathering(declared: &BTreeMap<String, DeclaredGathering>, within: Option<&str>) -> Option<WorldGathering> {
    declared.iter().find_map(|(key, gathering)| {
        let key = within.map_or_else(|| key.clone(), |within| format!("{within}.{key}"));
        let gather = match gathering {
            DeclaredGathering::CellWatch { each: Some(_), .. } => return Some(WorldGathering { key: format!("{key}.each"), gather: "members" }),
            DeclaredGathering::Clock {} | DeclaredGathering::CellWatch { each: None, .. } | DeclaredGathering::Field { .. } | DeclaredGathering::Focus { .. } => return None,
            DeclaredGathering::Record { parts } => return world_gathering(parts, Some(&key)),
            DeclaredGathering::World { .. } => "world",
            DeclaredGathering::Members { .. } => "members",
            DeclaredGathering::Readings { .. } => "readings",
            DeclaredGathering::Rows { .. } => "rows",
        };
        Some(WorldGathering { key, gather })
    })
}
```

Its conformance: a program gathering the clock and cell watches, at the
top and in a record, is world-free; a `field` reads its name from its
spelling, refuses a parameter it does not know, and is world-free; so
does a `focus` its band; each
world gathering (`world`,
`members`, `readings`, `rows`) is refused at declaration, naming its
gathering and its key, inside a record as at the top, and so is a
program's spelling read as a world-free one.

<a name="chunk-world-free-program-tests"></a><sub>[`src/read_program.rs`](../../crates/x0k-cell-manifest/src/read_program.rs) · `#world-free-program-tests`</sub>

```rust {#world-free-program-tests file="src/read_program.rs"}

#[cfg(test)]
mod world_free_tests {
    use super::*;

    fn declared(input: &str) -> DeclaredReadProgram {
        read_program_of(&format!(r#"{{"read_program": {{"bodies": [{{"runtime": "wasm-value", "module": "m", "entry": "e"}}], "answer": "document", "input": {input}}}}}"#)).expect("reads").expect("declared")
    }

    #[test]
    fn a_program_gathering_the_clock_and_cell_watches_is_world_free() {
        let program = declared(r#"{"t": {"gather": "clock"}, "w": {"gather": "cell_watch", "cell": "sessions", "verb": "transcript", "args": {"target": "$session"}}, "p": {"gather": "record", "parts": {"t": {"gather": "clock"}}}}"#);
        assert_eq!(WorldFreeProgram::of(program.clone()).expect("world-free").program(), &program);
    }

    #[test]
    fn a_field_gathering_reads_from_its_spelling_and_is_world_free() {
        let program = declared(r#"{"e": {"gather": "field", "name": "entry"}, "p": {"gather": "record", "parts": {"s": {"gather": "field", "name": "session"}}}}"#);
        assert_eq!(program.input["e"], DeclaredGathering::Field { name: "entry".into() });
        assert!(WorldFreeProgram::of(program).is_ok(), "a view field reads no world");
        let why = read_program_of(r#"{"read_program": {"bodies": [{"runtime": "wasm-value", "module": "m", "entry": "e"}], "answer": "document", "input": {"e": {"gather": "field", "name": "entry", "default": 1}}}}"#).expect_err("refused").to_string();
        assert!(why.contains("unknown field `default`"), "{why}");
        let why = read_program_of(r#"{"read_program": {"bodies": [{"runtime": "wasm-value", "module": "m", "entry": "e"}], "answer": "document", "input": {"e": {"gather": "field"}}}}"#).expect_err("refused").to_string();
        assert!(why.contains("missing field `name`"), "{why}");
    }

    #[test]
    fn a_focus_gathering_reads_its_band_from_its_spelling_and_is_world_free() {
        let program = declared(r#"{"open": {"gather": "focus", "band": "work"}, "p": {"gather": "record", "parts": {"o": {"gather": "focus", "band": "designs"}}}}"#);
        assert_eq!(program.input["open"], DeclaredGathering::Focus { band: "work".into() });
        assert!(WorldFreeProgram::of(program).is_ok(), "which room stands open reads no world");
        let why = read_program_of(r#"{"read_program": {"bodies": [{"runtime": "wasm-value", "module": "m", "entry": "e"}], "answer": "document", "input": {"o": {"gather": "focus", "band": "work", "uri": "x"}}}}"#).expect_err("refused").to_string();
        assert!(why.contains("unknown field `uri`"), "{why}");
        let why = read_program_of(r#"{"read_program": {"bodies": [{"runtime": "wasm-value", "module": "m", "entry": "e"}], "answer": "document", "input": {"o": {"gather": "focus"}}}}"#).expect_err("refused").to_string();
        assert!(why.contains("missing field `band`"), "{why}");
    }

    #[test]
    fn each_world_gathering_is_refused_at_declaration_by_name() {
        let refused = |input: &str, key: &str, gather: &'static str| {
            let why = WorldFreeProgram::of(declared(input)).expect_err("refused");
            assert_eq!(why, WorldGathering { key: key.to_owned(), gather }, "{input}");
            assert!(why.to_string().contains(&format!("`{key}` gathers `{gather}`")), "{why} names the key and the gathering");
        };
        refused(r#"{"t": {"gather": "clock"}, "w": {"gather": "world", "path": ["layers"]}}"#, "w", "world");
        refused(r#"{"m": {"gather": "members", "region": "x0k:r", "prefix": ""}}"#, "m", "members");
        refused(r#"{"r": {"gather": "readings", "key": "id"}}"#, "r", "readings");
        refused(r#"{"q": {"gather": "rows", "lens": "work", "prefix_at": "rows"}}"#, "q", "rows");
        refused(r#"{"p": {"gather": "record", "parts": {"t": {"gather": "clock"}, "w": {"gather": "world", "path": ["a"]}}}}"#, "p.w", "world");
        refused(r#"{"a": {"gather": "clock"}, "p": {"gather": "record", "parts": {"q": {"gather": "record", "parts": {"m": {"gather": "members", "region": "x0k:r", "prefix": ""}}}}}}"#, "p.q.m", "members");
    }

    #[test]
    fn a_world_gathering_is_refused_when_the_spelling_is_read_as_world_free() {
        let spelled = r#"{"bodies": [{"runtime": "wasm-value", "module": "m", "entry": "e"}], "answer": "document", "input": {"r": {"gather": "readings", "key": "id"}}}"#;
        let why = serde_json::from_str::<WorldFreeProgram>(spelled).expect_err("refused").to_string();
        assert!(why.contains("`r` gathers `readings`"), "{why}");
    }
}
```

#### A watch per member

Interface status of this part: ACCEPTED (intent fe51de8e), an amendment
of the read-program interface, accepted by the operator as it stands on
2026-11-18. It extends the accepted `cell_watch` clause above
(`x0k:architecture/host-maintained-views` §12): a watch spelled with
`each` is a set of watches, its part a record of their
`{rows, status, area}` keyed by member, and the set changes when the
region's members do as well as when a bound view field does. A
`cell_watch` with no `each` is unchanged.

A verb narrowed by one member (a publication's claims, asked by
`publication`) is asked once for each member a view stands, and a program
reads each member's answer by its uri. A `cell_watch` may say which
members it is made for with `each`, a `members` gathering:
`{"gather": "cell_watch", "cell": …, "verb": …, "args": {"publication":
"$each"}, "each": {"gather": "members", "region": …, "prefix": …}}`. A
host makes one watch for each member that gathering finds, in the
region's order, with `$each` bound to the member's uri past `prefix`
(`x0k:fleet/publication/x0k-folio` under `x0k:fleet/publication/` binds
`x0k-folio`; an empty prefix binds the whole uri), over any view field
named `each`. The part gathered is a record keyed by each member's uri,
each the `{rows, status, area}` its own watch gathers; a member whose
watch holds no answer is left out, and where none holds one the key is
left out (`entity-graph/world-spec/read-input`, "A watch per member").
A host lists the watches again when the store's regions change, so a
member that arrives opens its watch and one that leaves closes its own.
Arguments that bind no `$each` make one watch, which every member's key
gathers alike.

`each` holds only `members`: any other gathering there is refused by
name. Since it reads the members of a held region, a watch with `each`
reads a world, and a world-free program refuses it at declaration,
naming the watch's key dotted with `each` and the gathering `members`.

<a name="chunk-each-of"></a><sub>[`src/read_program.rs`](../../crates/x0k-cell-manifest/src/read_program.rs) · `#each-of`</sub>

```rust {#each-of file="src/read_program.rs"}

/// The members a `cell_watch` with `each` is made once for: one
/// region's members under a prefix, as `members` gathers them.
#[derive(Debug, Clone, PartialEq, Deserialize)]
#[serde(tag = "gather", rename_all = "snake_case", deny_unknown_fields)]
pub enum EachOf {
    /// The members of the region held at `region` whose uri starts with
    /// `prefix`, in the region's order.
    Members { region: String, prefix: String },
}
```

Its conformance: a watch's `each` reads from its spelling and a watch
with none reads `each` as none; an `each` gathering other than
`members`, or a parameter `members` does not know, is refused by name;
and a world-free program refuses a watch with `each`, at the top or in a
record, naming its key and `members`.

<a name="chunk-each-of-tests"></a><sub>[`src/read_program.rs`](../../crates/x0k-cell-manifest/src/read_program.rs) · `#each-of-tests`</sub>

```rust {#each-of-tests file="src/read_program.rs"}

#[cfg(test)]
mod each_tests {
    use super::*;

    fn declared(input: &str) -> Result<Option<DeclaredReadProgram>, serde_json::Error> {
        read_program_of(&format!(r#"{{"read_program": {{"bodies": [{{"runtime": "wasm-value", "module": "m", "entry": "e"}}], "answer": "ir", "input": {input}}}}}"#))
    }

    #[test]
    fn a_watch_per_member_reads_its_each_from_its_spelling() {
        let program = declared(
            r#"{"w": {"gather": "cell_watch", "cell": "verification", "verb": "verification.claims", "args": {"publication": "$each"},
                      "each": {"gather": "members", "region": "x0k:fleet/root", "prefix": "x0k:fleet/publication/"}},
                "one": {"gather": "cell_watch", "cell": "verification", "verb": "verification.claims"}}"#,
        )
        .expect("reads")
        .expect("declared");
        let each = EachOf::Members { region: "x0k:fleet/root".into(), prefix: "x0k:fleet/publication/".into() };
        let args = BTreeMap::from([("publication".to_owned(), serde_json::json!("$each"))]);
        assert_eq!(program.input["w"], DeclaredGathering::CellWatch { cell: "verification".into(), verb: "verification.claims".into(), node: None, args, each: Some(each), fields: Vec::new(), row: None });
        assert!(matches!(&program.input["one"], DeclaredGathering::CellWatch { each: None, .. }), "a watch with no each is one watch");
    }

    #[test]
    fn an_each_other_than_members_is_refused_by_name() {
        let refused = |each: &str, names: &str| {
            let why = declared(&format!(r#"{{"w": {{"gather": "cell_watch", "cell": "c", "verb": "v", "each": {each}}}}}"#)).expect_err("refused").to_string();
            assert!(why.contains(names), "{why} names {names}");
        };
        refused(r#"{"gather": "readings", "key": "id"}"#, "unknown variant `readings`");
        refused(r#"{"gather": "members", "region": "r", "prefix": "p", "depth": 2}"#, "unknown field `depth`");
        refused(r#"{"gather": "members", "region": "r"}"#, "missing field `prefix`");
    }

    #[test]
    fn a_world_free_program_refuses_a_watch_per_member_by_its_key() {
        let program = |input: &str| declared(input).expect("reads").expect("declared");
        let each = r#"{"gather": "cell_watch", "cell": "c", "verb": "v", "args": {"p": "$each"}, "each": {"gather": "members", "region": "r", "prefix": ""}}"#;
        let why = WorldFreeProgram::of(program(&format!(r#"{{"t": {{"gather": "clock"}}, "w": {each}}}"#))).expect_err("refused");
        assert_eq!(why, WorldGathering { key: "w.each".into(), gather: "members" });
        let why = WorldFreeProgram::of(program(&format!(r#"{{"p": {{"gather": "record", "parts": {{"w": {each}}}}}}}"#))).expect_err("refused");
        assert_eq!(why, WorldGathering { key: "p.w.each".into(), gather: "members" }, "inside a record as at the top");
        assert!(WorldFreeProgram::of(program(r#"{"w": {"gather": "cell_watch", "cell": "c", "verb": "v"}}"#)).is_ok(), "a watch with no each stays world-free");
    }
}
```

#### A watch's rows narrowed to their fields

Interface status of this part: PROPOSED (intent 82d711d1), an amendment
of the read-program interface, for the operator's review; a host builds
on it now. It changes no clause accepted above: a `cell_watch` that
names no `fields` gathers its rows whole, as it did.

A verb answers whole rows, and a program may read few of their fields.
The verification cell's disc view reads, of each claim
`verification.claims` answers, its `design`, `maturity` and
`validation`, while the verb's row also carries the claim's title,
description, actors, specs, what it requires and enables, and its
contexts: with every fleet-view publication's watch held from its
recording, those rows held about 95 KB of the owner view's 236,062 B
input, past nine tenths of the value runtime's 262,144 B limit, and kept
to their fields the input is 157,168 B (`verification/disc-view`, "The
narrow input"). A `cell_watch`
may name the fields its rows keep with `fields`:
`{"gather": "cell_watch", "cell": …, "verb": …, "args": {…}, "fields":
["design", "maturity", "validation"]}`.

- **Each row keeps the fields it names.** A row that is a record keeps
  each field `fields` names that it holds, and no other; a row that is
  not a record is handed on as it is. A field is a row's own key: what
  a kept field holds is kept whole, and nothing inside it is narrowed.
- **The watch's status and area are unchanged**, and so is which rows
  there are and their order: `fields` narrows each row, never the set,
  which stays the verb's arguments' to narrow.
- **No `fields` is whole rows.** A watch that names none gathers its
  rows as the verb answered them, byte for byte what it gathered before
  this part. An empty list is refused: on `members` an empty `fields`
  keeps no property, so here it would read as the opposite of what it
  says.
- **With `each`, every member's watch keeps the same fields.** `fields`
  sits on the watch beside `each`, never inside it: `each` still takes
  no `fields`, since it binds a watch per member by uri.
- **The watch is unchanged; the gatherer narrows.** A watch is still its
  cell, its verb and its bound arguments, and a host holds its answer
  whole (`entity-graph/world-spec/read-input`, "Cell watches"). The
  gatherer narrows the rows as it gathers the part, so every host that
  gathers through it hands its programs the narrowed rows, and its watch
  client changes nothing. Two declarations of one watch with different
  `fields` share its answer and each keeps its own fields. The watches'
  generation still moves on a change to the whole answer, so a change
  only to a field no program keeps gathers again; a host that holds the
  input it last called over (the shell canvas's reader) calls the
  program only when the narrowed input moved.
- **Which fields is the manifest's.** A field a program reads that
  `fields` leaves out reads as absent, which the program's own pinned
  shape refuses or defaults; so `fields` lists every field any program
  reading the watch reads, and a verb may add fields to its rows without
  growing the input.

Its conformance here: a watch's `fields` reads from its spelling, a
watch with none reads them as empty, and `fields` that is an empty list,
or not a list of texts, is refused, as is `fields` inside `each`. What
the gatherer hands over is the gatherer's suite.

<a name="chunk-watch-fields-tests"></a><sub>[`src/read_program.rs`](../../crates/x0k-cell-manifest/src/read_program.rs) · `#watch-fields-tests`</sub>

```rust {#watch-fields-tests file="src/read_program.rs"}

#[cfg(test)]
mod watch_fields_tests {
    use super::*;

    fn declared(input: &str) -> Result<Option<DeclaredReadProgram>, serde_json::Error> {
        read_program_of(&format!(r#"{{"read_program": {{"bodies": [{{"runtime": "wasm-value", "module": "m", "entry": "e"}}], "answer": "ir", "input": {input}}}}}"#))
    }

    #[test]
    fn a_watch_s_fields_read_from_their_spelling_and_none_reads_as_empty() {
        let program = declared(
            r#"{"w": {"gather": "cell_watch", "cell": "verification", "verb": "verification.claims", "args": {"publication": "$each"},
                      "each": {"gather": "members", "region": "x0k:fleet/root", "prefix": "x0k:fleet/publication/"}, "fields": ["design", "validation"]},
                "whole": {"gather": "cell_watch", "cell": "c", "verb": "v"}}"#,
        )
        .expect("reads")
        .expect("declared");
        let DeclaredGathering::CellWatch { fields, each, .. } = &program.input["w"] else { panic!("w is a watch") };
        assert_eq!(fields, &["design".to_owned(), "validation".to_owned()], "the fields its rows keep, as spelled");
        assert!(each.is_some(), "beside a watch per member");
        assert!(matches!(&program.input["whole"], DeclaredGathering::CellWatch { fields, .. } if fields.is_empty()), "a watch naming no fields keeps its rows whole");
        for spelled in [r#""design""#, r#"[1]"#] {
            let why = declared(&format!(r#"{{"w": {{"gather": "cell_watch", "cell": "c", "verb": "v", "fields": {spelled}}}}}"#)).expect_err("refused").to_string();
            assert!(why.contains("invalid type"), "fields {spelled}: {why}");
        }
        let why = declared(r#"{"w": {"gather": "cell_watch", "cell": "c", "verb": "v", "fields": []}}"#).expect_err("refused").to_string();
        assert!(why.contains("at least one field"), "an empty list, which would read as keeping none: {why}");
        let why = declared(r#"{"w": {"gather": "cell_watch", "cell": "c", "verb": "v", "each": {"gather": "members", "region": "r", "prefix": "", "fields": ["design"]}}}"#).expect_err("refused").to_string();
        assert!(why.contains("unknown field `fields`"), "each takes no fields: {why}");
    }

    #[test]
    fn a_watch_s_row_lookup_reads_from_its_spelling_and_empty_key_is_refused() {
        let program = declared(
            r#"{"e": {"gather": "cell_watch", "cell": "sessions", "verb": "open", "args": {"target": {"kind": "session", "session": {"id": "$session"}}},
                      "row": {"key": "id", "is": "$entry"}}}"#,
        )
        .expect("reads")
        .expect("declared");
        let DeclaredGathering::CellWatch { row, .. } = &program.input["e"] else { panic!("e is a watch") };
        assert_eq!(row, &Some(RowLookup { key: "id".into(), is: serde_json::json!("$entry") }));
        let why = declared(r#"{"e": {"gather": "cell_watch", "cell": "c", "verb": "v", "row": {"key": "", "is": "$entry"}}}"#).expect_err("refused").to_string();
        assert!(why.contains("non-empty key"), "{why}");
        let why = declared(r#"{"e": {"gather": "cell_watch", "cell": "c", "verb": "v", "row": {"key": "id", "is": "$entry", "extra": 1}}}"#).expect_err("refused").to_string();
        assert!(why.contains("unknown field `extra`"), "{why}");
    }
}
```

#### A watch narrowed to one row by key

Interface status of this part: PROPOSED (intent 1b66abcc), an amendment
of the read-program interface, for the operator's review. It changes no
clause accepted above: a `cell_watch` that names no `row` gathers its
rows whole, as it did.

An excerpt over a watched collection (such as one entry of a session's
`sessions.open`) shares the collection's one watch with the page and
with every sibling excerpt, rather than opening a watch per item. Without
key narrowing, every excerpt receives all N rows of the watch, costing
O(N^2) work across the page and exceeding the 256 KiB value-input limit
once a session grows past a few hundred entries. A `cell_watch` may name
the single row it reads with `row`:
`{"gather": "cell_watch", "cell": "sessions", "verb": "open", "args": {…},
"row": {"key": "id", "is": "$entry"}}`.

- **The watch is unchanged; the host indexes and narrows.** The watch is
  still its cell, verb and bound `args`, so every excerpt of a session
  shares one held answer. `key` names the row's own field; `is` is bound
  by the same `$field` / `$$` rule as `args` (leaving the key out when an
  unbound field is named).
- **The gathered shape stays `{rows, status, area}`.** `rows` holds a
  one-element list containing the matching row (narrowed by `fields` if
  named), or an empty list when no row carries that key value, so a
  program reading `{rows, status, area}` reads the same shape in O(1)
  input size regardless of the collection's length.

#### Excerpts

Interface status of this part: ACCEPTED (intent 972a16e5), an amendment
of the read-program interface, accepted by the operator on 2026-11-20. It
changes no clause accepted above. It is the cell's side of
`host-maintained-views`' "Answer kinds": a page host fills each
transclusion in a `document` answer read-only, and the
`x0k:session/…` excerpt reads its entries through a `cell_watch`.

A cell manifest declares its excerpts under `excerpts`: a record whose
every key is a **ref pattern** and whose every value is a read program in
the shape `read_program` has (`bodies`, `answer`, `input`). Its spelling,
such as this one, whose module and verb are illustrative (the sessions
cell's own declaration is its own):

```json
"excerpts": {
  "x0k:session/{session}/entry/{entry}": {
    "bodies": [{"runtime": "wasm-value", "module": "entry-excerpt", "entry": "entry_excerpt"}],
    "answer": "document",
    "input": {"entry": {"gather": "cell_watch", "cell": "sessions", "verb": "entry", "args": {"session": "$session", "entry": "$entry"}}}
  }
}
```

A page host that meets a transclusion asks a cell's excerpts,
`match_excerpt`, with its ref. The ref matches a pattern when it has as
many `/`-separated segments as the pattern, each literal segment equal
and each placeholder segment non-empty. The host is handed that
pattern's program and the view fields the placeholders bind, each named
part's segment as text, as the ref spells it (nothing is decoded, and a
`#` or `?` stays in its segment), which the program's `$field` arguments
bind as any view's do. A part whose text holds a `/` spans two segments,
so a pattern names it only where its segment count is fixed. It gathers
through
`gather_view` and draws the answer's tree read-only inside the
transclusion. A ref that matches no pattern is handed nothing, and the
host draws it as a plain link. The cell that answers an excerpt declares
it; the host names no cell's refs.

The reader refuses at declaration, whole and by name:

- a pattern whose segment is empty, or holds `{` or `}` without being a
  whole `{name}` (a placeholder is a whole segment; its name is letters,
  digits, `_` and `-`), or that names one field twice;
- an excerpt whose `answer` is not `document`, since a transclusion shows
  a page's material, never a drawing;
- an excerpt whose program gathers a world ("A view with no world"),
  since a page host has none;
- an excerpt whose program gathers a `field` its pattern does not bind,
  since an excerpt's view fields are its pattern's named parts and no
  others (a pattern with none has no view fields);
- two of the cell's patterns that can match one ref: of as many
  segments, and at every segment either both literal and equal or one a
  placeholder. So no ref matches two of one cell's excerpts, and which
  one answers never depends on their order.

This reader holds one manifest. Two cells whose patterns can match one
ref are not refused here: which cell's excerpts a host asks is the
host's, and a check across the manifests a host holds is not built.

Two excerpts under one pattern's spelling are not refused; the last one
spelled stands, as for a read program's parts. `excerpts_of` reads the
excerpts alone out of a manifest's text, as `read_program_of` reads the
program, and a manifest that declares none has none.

<a name="chunk-excerpts"></a><sub>[`src/read_program.rs`](../../crates/x0k-cell-manifest/src/read_program.rs) · `#excerpts`</sub>

```rust {#excerpts file="src/read_program.rs"}

/// A view's own parameters and selection, by field: what a `field`
/// gathering reads, what a `$field` argument of a cell watch binds, and
/// what an excerpt's placeholders bind.
pub type ViewFields = BTreeMap<String, x0k_datum::Datum>;

/// A cell's excerpts, as its manifest declares them: by ref pattern, the
/// world-free program answering the document a transclusion of a
/// matching ref shows. No two of its patterns match one ref.
#[derive(Debug, Clone, Default, PartialEq)]
pub struct DeclaredExcerpts {
    excerpts: Vec<(RefPattern, WorldFreeProgram)>,
}

/// A ref pattern: its `/`-separated segments, each a literal or a whole
/// `{name}` placeholder.
#[derive(Debug, Clone, PartialEq, Eq)]
struct RefPattern {
    spelled: String,
    segments: Vec<PatternSegment>,
}

#[derive(Debug, Clone, PartialEq, Eq)]
enum PatternSegment {
    Literal(String),
    Field(String),
}

/// An excerpt declaration the reader refuses, naming its pattern.
#[derive(Debug, Clone, PartialEq, Eq)]
pub enum ExcerptRefused {
    /// A segment that is empty, or holds a brace without being a whole
    /// `{name}`.
    Segment { pattern: String, segment: String },
    /// A field the pattern names twice.
    FieldTwice { pattern: String, field: String },
    /// An answer kind other than `document`.
    Answer { pattern: String, answer: AnswerKind },
    /// Two patterns that can match one ref.
    Overlap { pattern: String, other: String },
    /// A `field` gathering naming a view field the pattern does not bind.
    Field { pattern: String, field: String },
}

impl std::fmt::Display for ExcerptRefused {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        match self {
            ExcerptRefused::Segment { pattern, segment } => write!(f, "excerpt `{pattern}`: segment `{segment}` is neither a literal nor a whole `{{name}}` placeholder"),
            ExcerptRefused::FieldTwice { pattern, field } => write!(f, "excerpt `{pattern}`: names the field `{field}` twice"),
            ExcerptRefused::Answer { pattern, answer } => {
                let spelled = match answer {
                    AnswerKind::Ir => "ir",
                    AnswerKind::Document => "document",
                    AnswerKind::Params => "params",
                };
                write!(f, "excerpt `{pattern}`: answers `{spelled}`, and an excerpt answers `document`")
            }
            ExcerptRefused::Overlap { pattern, other } => write!(f, "excerpts `{other}` and `{pattern}` can match one ref"),
            ExcerptRefused::Field { pattern, field } => write!(f, "excerpt `{pattern}`: gathers the view field `{field}`, which the pattern does not bind"),
        }
    }
}

impl std::error::Error for ExcerptRefused {}

impl RefPattern {
    /// The pattern `spelled`, its segments checked.
    fn parse(spelled: &str) -> Result<RefPattern, ExcerptRefused> {
        let named = |name: &str| !name.is_empty() && name.chars().all(|c| c.is_ascii_alphanumeric() || c == '_' || c == '-');
        let mut segments = Vec::new();
        for segment in spelled.split('/') {
            let refused = || ExcerptRefused::Segment { pattern: spelled.to_owned(), segment: segment.to_owned() };
            let parsed = match segment.strip_prefix('{').and_then(|rest| rest.strip_suffix('}')) {
                Some(name) if named(name) => PatternSegment::Field(name.to_owned()),
                Some(_) => return Err(refused()),
                None if segment.is_empty() || segment.contains(['{', '}']) => return Err(refused()),
                None => PatternSegment::Literal(segment.to_owned()),
            };
            if let PatternSegment::Field(field) = &parsed {
                if segments.contains(&parsed) {
                    return Err(ExcerptRefused::FieldTwice { pattern: spelled.to_owned(), field: field.clone() });
                }
            }
            segments.push(parsed);
        }
        Ok(RefPattern { spelled: spelled.to_owned(), segments })
    }

    /// The fields `reference` binds, when it matches: as many segments,
    /// each literal equal and each placeholder's segment non-empty.
    fn bind(&self, reference: &str) -> Option<ViewFields> {
        let parts: Vec<&str> = reference.split('/').collect();
        if parts.len() != self.segments.len() {
            return None;
        }
        let mut fields = ViewFields::new();
        for (segment, part) in self.segments.iter().zip(parts) {
            match segment {
                PatternSegment::Literal(literal) if literal == part => {}
                PatternSegment::Field(field) if !part.is_empty() => {
                    fields.insert(field.clone(), x0k_datum::Datum::Text(part.to_owned()));
                }
                _ => return None,
            }
        }
        Some(fields)
    }

    /// Whether some ref matches both: as many segments, and at each both
    /// literal and equal or one a placeholder. Literals are never empty,
    /// so a placeholder matches whatever literal stands beside it.
    fn overlaps(&self, other: &RefPattern) -> bool {
        self.segments.len() == other.segments.len()
            && self.segments.iter().zip(&other.segments).all(|pair| match pair {
                (PatternSegment::Literal(a), PatternSegment::Literal(b)) => a == b,
                _ => true,
            })
    }
}

impl DeclaredExcerpts {
    /// The excerpt `reference` matches, with the view fields its
    /// placeholders bind; none where it matches no pattern, and the host
    /// draws the ref as a plain link.
    pub fn match_excerpt(&self, reference: &str) -> Option<(&WorldFreeProgram, ViewFields)> {
        self.excerpts.iter().find_map(|(pattern, program)| Some((program, pattern.bind(reference)?)))
    }

    /// The patterns declared, in their spelling's order.
    pub fn patterns(&self) -> impl Iterator<Item = &str> {
        self.excerpts.iter().map(|(pattern, _)| pattern.spelled.as_str())
    }

    /// Whether the cell declares no excerpt.
    pub fn is_empty(&self) -> bool {
        self.excerpts.is_empty()
    }

    /// The excerpts `spelled` declares, each pattern and answer checked
    /// and no two patterns matching one ref.
    fn of(spelled: BTreeMap<String, WorldFreeProgram>) -> Result<DeclaredExcerpts, ExcerptRefused> {
        let mut excerpts: Vec<(RefPattern, WorldFreeProgram)> = Vec::new();
        for (spelling, program) in spelled {
            let pattern = RefPattern::parse(&spelling)?;
            let answer = program.program().answer;
            if answer != AnswerKind::Document {
                return Err(ExcerptRefused::Answer { pattern: spelling, answer });
            }
            let bound: Vec<&str> = pattern.segments.iter().filter_map(|segment| match segment {
                PatternSegment::Field(field) => Some(field.as_str()),
                PatternSegment::Literal(_) => None,
            }).collect();
            if let Some(field) = unbound_field(&program.program().input, &bound) {
                return Err(ExcerptRefused::Field { pattern: spelling, field: field.to_owned() });
            }
            if let Some((other, _)) = excerpts.iter().find(|(other, _)| other.overlaps(&pattern)) {
                return Err(ExcerptRefused::Overlap { pattern: spelling, other: other.spelled.clone() });
            }
            excerpts.push((pattern, program));
        }
        Ok(DeclaredExcerpts { excerpts })
    }
}

/// The first `field` gathering of `declared`, records walked, naming a
/// view field not among `bound`.
fn unbound_field<'a>(declared: &'a BTreeMap<String, DeclaredGathering>, bound: &[&str]) -> Option<&'a str> {
    declared.values().find_map(|gathering| match gathering {
        DeclaredGathering::Field { name } if !bound.contains(&name.as_str()) => Some(name.as_str()),
        DeclaredGathering::Record { parts } => unbound_field(parts, bound),
        _ => None,
    })
}

impl<'de> Deserialize<'de> for DeclaredExcerpts {
    fn deserialize<D: serde::Deserializer<'de>>(deserializer: D) -> Result<Self, D::Error> {
        DeclaredExcerpts::of(BTreeMap::<String, WorldFreeProgram>::deserialize(deserializer)?).map_err(serde::de::Error::custom)
    }
}

/// The excerpts the manifest text `manifest_json` declares, reading
/// nothing else of it; none where it declares none.
pub fn excerpts_of(manifest_json: &str) -> Result<DeclaredExcerpts, serde_json::Error> {
    #[derive(Deserialize)]
    struct Declares {
        #[serde(default)]
        excerpts: DeclaredExcerpts,
    }
    serde_json::from_str::<Declares>(manifest_json).map(|declares| declares.excerpts)
}
```

Its conformance: a session entry's ref matches the session pattern and
binds its two named parts as text; a ref of another length, another
literal or an empty placeholder segment matches nothing; two patterns
that can match one ref are refused naming both, while two that differ in
a literal stand; an answer other than `document` is refused naming it; a
brace that is not a whole segment, an empty segment and a field named
twice are refused naming the segment or field; an excerpt gathering a
world is refused, and so is one gathering a view field its pattern does
not bind, inside a record as at the top; a manifest without `excerpts` has none, and a cell
manifest carries what `excerpts_of` reads.

<a name="chunk-excerpts-tests"></a><sub>[`src/read_program.rs`](../../crates/x0k-cell-manifest/src/read_program.rs) · `#excerpts-tests`</sub>

```rust {#excerpts-tests file="src/read_program.rs"}

#[cfg(test)]
mod excerpt_tests {
    use super::*;
    use x0k_datum::Datum;

    /// A manifest declaring `excerpts`, each pattern's program answering
    /// `answer` over `input`.
    fn manifest(patterns: &[&str], answer: &str, input: &str) -> String {
        let excerpts: Vec<String> = patterns
            .iter()
            .map(|pattern| format!(r#""{pattern}": {{"bodies": [{{"runtime": "wasm-value", "module": "m", "entry": "e"}}], "answer": "{answer}", "input": {input}}}"#))
            .collect();
        format!(r#"{{"view": "sessions", "excerpts": {{{}}}}}"#, excerpts.join(", "))
    }

    const WATCH: &str = r#"{"entry": {"gather": "cell_watch", "cell": "sessions", "verb": "entry", "args": {"session": "$session", "entry": "$entry"}}}"#;

    fn refused(text: &str, names: &str) {
        let why = excerpts_of(text).expect_err("refused").to_string();
        assert!(why.contains(names), "{why} names {names}");
    }

    #[test]
    fn a_ref_matching_a_pattern_binds_its_named_parts_as_view_fields() {
        let program = |verb: &str| format!(r#"{{"bodies": [{{"runtime": "wasm-value", "module": "m", "entry": "e"}}], "answer": "document", "input": {{"w": {{"gather": "cell_watch", "cell": "sessions", "verb": "{verb}", "args": {{"session": "$session"}}}}}}}}"#);
        let text = format!(r#"{{"excerpts": {{"x0k:session/{{session}}/entry/{{entry}}": {}, "x0k:session/{{session}}": {}}}}}"#, program("entry"), program("session"));
        let excerpts = excerpts_of(&text).expect("reads");
        let verb = |found: &WorldFreeProgram| match &found.program().input["w"] {
            DeclaredGathering::CellWatch { verb, .. } => verb.clone(),
            other => panic!("a watch: {other:?}"),
        };
        let (entry, fields) = excerpts.match_excerpt("x0k:session/s-1/entry/e-7").expect("matches");
        assert_eq!(fields, ViewFields::from([("entry".to_owned(), Datum::Text("e-7".into())), ("session".to_owned(), Datum::Text("s-1".into()))]), "each named part's segment, as text");
        assert_eq!((entry.program().answer, verb(entry)), (AnswerKind::Document, "entry".to_owned()), "the entry pattern's own program");
        let (session, whole) = excerpts.match_excerpt("x0k:session/s-1").expect("the session's own pattern matches");
        assert_eq!(whole, ViewFields::from([("session".to_owned(), Datum::Text("s-1".into()))]));
        assert_eq!(verb(session), "session", "the session pattern's own program");
    }

    #[test]
    fn a_ref_matching_no_pattern_is_handed_nothing() {
        let excerpts = excerpts_of(&manifest(&["x0k:session/{session}/entry/{entry}"], "document", WATCH)).expect("reads");
        for reference in ["x0k:session/s-1", "x0k:session/s-1/entry/e-7/more", "x0k:seat/s-1/entry/e-7", "x0k:session//entry/e-7", "x0k:session/s-1/entry/", "https://example.org/a"] {
            assert!(excerpts.match_excerpt(reference).is_none(), "{reference} is drawn as a plain link");
        }
        let none = excerpts_of(r#"{"view": "v"}"#).expect("a manifest with no excerpts reads");
        assert!(none.is_empty() && none.match_excerpt("x0k:session/s-1/entry/e-7").is_none(), "a manifest without excerpts has none");
    }

    #[test]
    fn two_patterns_that_can_match_one_ref_are_refused() {
        refused(&manifest(&["x0k:session/{session}/entry/{entry}", "x0k:session/{s}/entry/{e}"], "document", "{}"), "can match one ref");
        refused(&manifest(&["x0k:session/{session}/entry/{entry}", "x0k:session/main/entry/{entry}"], "document", "{}"), "`x0k:session/main/entry/{entry}`");
        refused(&manifest(&["{scheme}/s/entry/{entry}", "x0k:session/{s}/entry/e"], "document", "{}"), "can match one ref");
        let apart = excerpts_of(&manifest(&["x0k:session/{session}/entry/{entry}", "x0k:session/{session}/turn/{entry}", "x0k:session/{session}"], "document", "{}")).expect("patterns no ref matches together stand");
        assert_eq!(apart.patterns().count(), 3);
    }

    #[test]
    fn an_excerpt_answering_other_than_a_document_is_refused() {
        refused(&manifest(&["x0k:session/{session}/entry/{entry}"], "ir", WATCH), "answers `ir`, and an excerpt answers `document`");
    }

    #[test]
    fn a_placeholder_is_a_whole_segment_named_once() {
        refused(&manifest(&["x0k:session/s-{session}/entry/{entry}"], "document", "{}"), "segment `s-{session}`");
        refused(&manifest(&["x0k:session/{session}x/entry/{entry}"], "document", "{}"), "segment `{session}x`");
        refused(&manifest(&["x0k:session/{}/entry/{entry}"], "document", "{}"), "segment `{}`");
        refused(&manifest(&["x0k:session/{session}/"], "document", "{}"), "segment ``");
        refused(&manifest(&["x0k:session/{session}/entry/{session}"], "document", "{}"), "the field `session` twice");
    }

    #[test]
    fn an_excerpt_gathering_a_world_is_refused() {
        refused(&manifest(&["x0k:session/{session}"], "document", r#"{"w": {"gather": "world", "path": ["a"]}}"#), "`w` gathers `world`");
    }

    #[test]
    fn an_excerpt_gathering_a_field_its_pattern_does_not_bind_is_refused() {
        excerpts_of(&manifest(&["x0k:session/{session}/entry/{entry}"], "document", r#"{"e": {"gather": "field", "name": "entry"}, "p": {"gather": "record", "parts": {"s": {"gather": "field", "name": "session"}}}}"#)).expect("fields the pattern binds stand");
        refused(&manifest(&["x0k:session/{session}"], "document", r#"{"e": {"gather": "field", "name": "entry"}}"#), "the view field `entry`, which the pattern does not bind");
        refused(&manifest(&["x0k:session/{session}"], "document", r#"{"p": {"gather": "record", "parts": {"e": {"gather": "field", "name": "entry"}}}}"#), "the view field `entry`");
        refused(&manifest(&["x0k:session/main"], "document", r#"{"s": {"gather": "field", "name": "session"}}"#), "the view field `session`");
    }

    #[test]
    fn a_cell_manifest_carries_the_excerpts_it_declares() {
        let as_cell = |text: &str| {
            let mut raw: serde_json::Value = serde_json::from_str(text).expect("JSON");
            raw["binding"] = serde_json::json!({"slot": "sessions.page", "source": {}});
            crate::cell_manifest::parse_manifest_value(raw)
        };
        let text = manifest(&["x0k:session/{session}/entry/{entry}"], "document", WATCH);
        let cell = as_cell(&text).expect("the manifest reads as a cell");
        assert!(!cell.excerpts.is_empty() && cell.excerpts == excerpts_of(&text).expect("reads"), "the cell's manifest carries what excerpts_of reads");
        let why = format!("{:#}", as_cell(&manifest(&["x0k:session/{session}"], "ir", "{}")).expect_err("refused"));
        assert!(why.contains("an excerpt answers `document`"), "a cell manifest is refused whole for a refused excerpt: {why}");
    }
}
```

### Admitting an autonomous entrypoint

Alice's triage cell exposes both a queue and an owner settlement. Both read
claims, but only the owner can choose an entry and settlement kind. The
`reconciliation` list selects route kinds; `caller_inputs` states each
route's required caller fields. A selected route must explicitly declare
an empty caller-input list. Missing information is not evidence that a
route accepts a host-only body. Read keys, the `kind` discriminator,
`as_of`, and journaled reconciliation context are supplied by the host and
are not caller fields.

Selection resolves to the existing intent route, so there is no second
copy of its read declaration. Validation is pure and runs before the
loader returns a usable manifest:

<a name="chunk-validate-reconciliation-selection"></a><sub>[`src/cell_manifest.rs`](../../crates/x0k-cell-manifest/src/cell_manifest.rs) · `#validate-reconciliation-selection` · assembles [resolve-reconciliation-route](#chunk-resolve-reconciliation-route) · [check-reconciliation-inputs](#chunk-check-reconciliation-inputs)</sub>

```rust {#validate-reconciliation-selection file="src/cell_manifest.rs"}
impl CellManifest {
    /// Resolve explicitly admitted autonomous routes; never infer selection
    /// from a read set. This validates declarations, not a seed's behavior.
    pub fn reconciliation_routes(&self) -> Result<Vec<&crate::binding::IntentRoute>> {
        use crate::binding::IntentAction;
        let mut selected = Vec::new();
        let mut seen = std::collections::BTreeSet::new();
        for kind in &self.reconciliation {
            <<resolve-reconciliation-route>>
            <<check-reconciliation-inputs>>
            selected.push(route);
        }
        Ok(selected)
    }
}
```

A duplicate selection or route name is ambiguous. We refuse it instead of
letting order decide how often a cell runs:

<a name="chunk-resolve-reconciliation-route"></a><sub>[`src/lib.rs`](../../crates/x0k-cell-manifest/src/lib.rs) · `#resolve-reconciliation-route`</sub>

```rust {#resolve-reconciliation-route}
if !seen.insert(kind) {
    return Err(anyhow!("duplicate reconciliation route {kind}"));
}
let routes: Vec<_> = self.binding.intents.iter()
    .filter(|route| &route.kind == kind).collect();
if routes.len() != 1 {
    return Err(anyhow!("reconciliation route {kind} must name exactly one declared route"));
}
let route = routes[0];
```

An autonomous route consumes a fact-backed read set and no required caller
fields. The manifest states this contract explicitly; it cannot prove the
seed honors it. Ordinary fold execution and error recording still apply
to an admitted route:

<a name="chunk-check-reconciliation-inputs"></a><sub>[`src/lib.rs`](../../crates/x0k-cell-manifest/src/lib.rs) · `#check-reconciliation-inputs`</sub>

```rust {#check-reconciliation-inputs}
match &route.action {
    IntentAction::Fold { reads: Some(reads), .. }
        if !reads.set.is_empty() && !reads.keys.is_empty() => {}
    _ => return Err(anyhow!("reconciliation route {kind} requires fact-backed fold reads")),
}
match self.caller_inputs.get(kind) {
    Some(fields) if fields.is_empty() => {}
    Some(_) => return Err(anyhow!("reconciliation route {kind} requires caller inputs")),
    None => return Err(anyhow!("reconciliation route {kind} has unknown caller inputs")),
}
```

The binding says what a cell *reads* and what verbs it answers; the
services block says what its fold may *reach*. Both are declarations in
the same file for the same reason: a cell's unit is the thing a host is
handed, so a capability the manifest does not name is one no host will
perform (`cell-substrate` §8, "Faces project, hosts execute" — every non-substrate
effect goes through the declared-service path, never an unchecked
registry). The vocabulary is `operation-surface`'s: exact `/service/op`
ids and a side-effect ceiling, never a wildcard.

A shared program is declared the same way and for the same reason. Where
a service names something the host can *dial*, a program names a seed the
program lane *delivers* — one canonical rule several cells must fold
identically, the settlement fold being the case that forced the table to
exist. The value is a seed reference in the lane's own two spellings, so
a cell that wants whatever the lane carries writes the name as a bare
string and a cell that pins a version writes the pin; nothing here
resolves either, because resolution is the host's lane and not the
schema's.

A WASM value module uses `{ "wasm_sha256": "…" }`. Its digest addresses
executable bytes in the program lane, not a surface source hash. Seed-only
consumers receive no surface reference for this form and must refuse explicitly.
Unknown or mixed declaration fields are rejected instead of degrading to a seed.

<a name="chunk-cell-manifest-programs"></a><sub>[`src/cell_manifest.rs`](../../crates/x0k-cell-manifest/src/cell_manifest.rs) · `#cell-manifest-programs`</sub>

```rust {#cell-manifest-programs file="src/cell_manifest.rs"}
/// One declared program: a PLAN seed or a content-pinned WASM value module. The
/// bare-string form is the lane's stable name; the object form pins a
/// version, and a pin wins over a name exactly as it does for a
/// surface.
#[derive(Debug, Clone, Deserialize)]
#[serde(untagged, deny_unknown_fields)]
pub enum DeclaredProgram {
    Wasm { wasm_sha256: String },
    Name(String),
    Ref {
        #[serde(default)]
        name: Option<String>,
        #[serde(default)]
        hash: Option<String>,
    },
}

impl DeclaredProgram {
    /// The program as the seed reference a lane resolves — the same
    /// value a surface would hand it. WASM value modules have no seed reference.
    pub fn surface(&self) -> Option<SurfaceRef> {
        match self {
            Self::Wasm { .. } => None,
            Self::Name(name) => Some(SurfaceRef::Seed { name: Some(name.clone()), hash: None }),
            Self::Ref { name, hash } => {
                Some(SurfaceRef::Seed { name: name.clone(), hash: hash.clone() })
            }
        }
    }
}
```

Classes travel as strings and stay strings here. Parsing them into the
ceiling lattice is the host's act, because the host is the enforcement
edge and an unreadable class must refuse there rather than degrade into
a permissive default on the way in — which also keeps this schema, which
compiles to wasm, clear of the host's crates.

<a name="chunk-cell-manifest-services"></a><sub>[`src/cell_manifest.rs`](../../crates/x0k-cell-manifest/src/cell_manifest.rs) · `#cell-manifest-services`</sub>

```rust {#cell-manifest-services file="src/cell_manifest.rs"}
/// One service a cell's fold may reach, and what it may reach on it.
#[derive(Debug, Clone, Deserialize)]
pub struct DeclaredService {
    /// The id an effect tag names ahead of its slash: `gcal` in
    /// `gcal/patch`.
    pub id: String,
    /// What the cell asks to wield on this service.
    pub grant: ServiceGrant,
    /// The operations the service offers, each carrying the class its
    /// calls are admitted against.
    #[serde(default)]
    pub operations: Vec<DeclaredOperation>,
}

/// A cell's ask on one service: the exact ids, and the ceiling.
#[derive(Debug, Clone, Deserialize)]
pub struct ServiceGrant {
    /// `/service/operation` ids, matched whole. No prefixes, no globs.
    #[serde(default)]
    pub tools: Vec<String>,
    /// The `side_effect` class string the host parses into its ceiling
    /// lattice; absent leaves the host's undeclared default.
    #[serde(default)]
    pub effect_ceiling: Option<String>,
    /// Ceilings per operation and per unit, keyed by the operation's full
    /// name: `{"model/complete": {"output_tokens": N}}`. A request stating
    /// more is refused.
    #[serde(default)]
    pub limits: x0k_runtime_contract::OperationLimits,
    /// The scopes the cell's calls on this service may read and write,
    /// each a path prefix ending at a component: `facts/x0k:wiki/` is the
    /// facts under `x0k:wiki/`. A service that reads or writes by scope
    /// refuses a call outside them; a cell that names none is granted no
    /// scope on it.
    #[serde(default)]
    pub reads: Vec<String>,
    /// On the `cog` service of a carried cell, the compositions its walks
    /// may run, each by its pin beside its visit ceiling: `cog/open` of any
    /// other is refused.
    #[serde(default)]
    pub walks: Vec<PinnedWalk>,
    /// On the same service, the walker those walks are driven by: a
    /// carried cell's walk under any other, or with none named, is refused.
    #[serde(default)]
    pub walker: Option<String>,
}

/// A composition a carried cell's walks may run: its pin, the BLAKE3 of
/// its seed, and the most visits its walk is granted, whatever ceiling the
/// walk asks. A walk whose pin declares no ceiling is refused.
#[derive(Debug, Clone, Deserialize)]
pub struct PinnedWalk {
    pub composition: String,
    #[serde(default)]
    pub ceiling: Option<u64>,
}

/// One operation of a declared service, with the class it declares.
#[derive(Debug, Clone, Deserialize)]
pub struct DeclaredOperation {
    pub name: String,
    pub side_effect: String,
}
```

A route's `reads` names a vocabulary set by uri, and until this block
existed nothing in the manifest said what that uri *is*. The set's
membership, its fold rules and the projection it materializes into live
on the spine, as facts (`x0k:architecture/read-set-binding` §3), which
is right — a loader must be able to read a store nobody explained to it.
But facts have to be put there by something, and for sci that something
was a Python migration. An installation with no Python therefore had an
empty spine, an unregistered set, and a read verb that refused before
there was anything to read.

So the manifest carries the declaration and the spine carries the
registration, the same way the manifest carries a service grant and the
host carries the admission. A cell's unit is the thing a host is handed:
its surface, its routes, the services its fold may reach, and now the
vocabulary its routes read. What a host does with this block —
`cell-dispatch` states it on
the spine before the first durable read binds it — is the host's act,
not this schema's, exactly as parsing a side-effect class is.

The rendering rule is total and states nothing it was not told: one
fact per field the declaration wrote, plus the set's own class, because
declaring a vocabulary set is asserting that it is one. A concept with
no fold rule is a class — a class is never a predicate, so nothing folds
at its coordinate — and a uri ending in a colon is a family, a prefix
standing for every predicate beneath it.

A predicate the cell itself declares may also be marked `indexed`: the
store then keeps its value-to-entities lookup at every cut
(`x0k:architecture/declared-indexes` §6). Only a predicate's declarer may
say so, and the statement names the cell, so a host refuses the mark on a
predicate a ratified module declares, or one another cell already marks.

A set the host enters from a pinned roster also carries the path of the
manifest it was entered from. A registration that would replace an earlier
declaration reads the roster beside that manifest to learn whether the
cell owns what it restates. A set read any other way carries no path and
supersedes nothing (`malleable-runtime/cell-dispatch.md`, "The diff also
supersedes").

<a name="chunk-cell-manifest-vocabulary"></a><sub>[`src/cell_manifest.rs`](../../crates/x0k-cell-manifest/src/cell_manifest.rs) · `#cell-manifest-vocabulary`</sub>

```rust {#cell-manifest-vocabulary file="src/cell_manifest.rs"}
/// One vocabulary set a cell declares, in the manifest whose routes
/// name it.
#[derive(Debug, Clone, Deserialize)]
pub struct DeclaredVocabulary {
    /// The set's stable identity: the uri a route's `reads` names.
    pub set: String,
    /// The read-set type the registration binds this set to.
    pub read_set_type: String,
    /// The JSON projection the set materializes into, for a set whose
    /// consumer is a program rather than a derived Rust type. Absent
    /// on a set only a derived Rust type reads.
    #[serde(default)]
    pub read_set_shape: Option<Value>,
    /// Every concept the set holds, in the order they register.
    #[serde(default)]
    pub concepts: Vec<DeclaredConcept>,
    /// The cell whose manifest declares the set, the namer of its
    /// `indexed` marks: filled when the manifest is parsed, empty for a set
    /// read on its own.
    #[serde(skip)]
    pub cell: String,
    /// The pinned manifest the host entered the set from, whose roster
    /// says what the cell owns: filled by the host's entry registration,
    /// empty for a set read any other way.
    #[serde(skip)]
    pub manifest: Option<PathBuf>,
}

/// One concept of a declared set: its uri, and whatever a reader needs
/// in order to fold assertions at its coordinate.
#[derive(Debug, Clone, Deserialize)]
pub struct DeclaredConcept {
    /// The class, predicate, or family uri. A uri ending in a colon is
    /// a family: a prefix standing for every predicate beneath it.
    pub uri: String,
    /// The class this predicate belongs to, when it belongs to one.
    /// A predicate meaning the same thing on every class declares none.
    #[serde(default)]
    pub domain: Option<String>,
    /// How a reader resolves many assertions at one coordinate. A class
    /// declares none, which is what makes it a class.
    #[serde(default)]
    pub fold_rule: Option<String>,
    /// A human name for the concept, when the vocabulary is announced
    /// to a reader of the plane as well as declared to a loader.
    #[serde(default)]
    pub label: Option<String>,
    /// Prose for the label, on the same terms.
    #[serde(default)]
    pub comment: Option<String>,
    /// Whether the store keeps this predicate's value-to-entities lookup.
    /// Only the predicate's declarer marks it.
    #[serde(default)]
    pub indexed: bool,
}
```

## What a cell says it will read

A cell that writes claims about entries takes on an obligation, and
`x0k:architecture/claim-settlement` §9 is blunt about why the obligation
has to be *stated* rather than inferred: a settlement fold that cannot
see who is still reading cannot tell an entry nobody has got to from an
entry everybody declined, and answering one as the other is either a
queue full of unread things or a settlement decided before the reader
spoke. So the same manifest that names a service grant and a vocabulary
set names the claim obligation too, and a host states it as the roster
the fold reads.

Three things are declared and nothing else. The **kinds** this cell may
bid, each with the **polarities** it uses and what a settling bid of
that kind carries — a queue has to phrase what settling would do before
anything has settled, so the product is declared ahead of the first
claim rather than read off one. The **horizon**, which is
how far back the obligation reaches; it bounds both the outstanding set
and the re-reading a roster change triggers, so a cell that stated none
would re-open every entry that ever arrived. And a **brief**, prose a
renderer needs when the claimant's turn is a model completion; a fold
claimant needs none, because its reading *is* its fold.

A kind's product is stated twice over, and the two halves answer
different questions. The vocabulary **set** names where the consumer
vocabulary is defined, so a reader can find its members, labels and fold
rules. The **descriptors** — one per field, each a predicate, the value
type it takes and whether it must be present — say what of it a settling
bid may actually write, and they are the half a bid is admitted against:
`claim-settlement` §2 makes a claim naming an unregistered product
malformed, and this is the registration that decides. Declaring the set
alone left that registration to whoever installed the cell, which in
practice meant nobody: an admitting host read the admissible predicates
off the consumer set's projection shape, and a kind whose set declared
none admitted no product at all — a contract the cell never wrote.

`default` is the horizon almost every cell wants and is deliberately not
a number here. What counts as recent is an installation's judgment, not
a cell's, so the manifest names the policy and the host resolves it —
which is also why a reader of the spine never sees the word: the
declaration it folds carries the resolved recency, because a reader at a
cut cannot see the host's configuration.

<a name="chunk-cell-manifest-claimant"></a><sub>[`src/cell_manifest.rs`](../../crates/x0k-cell-manifest/src/cell_manifest.rs) · `#cell-manifest-claimant`</sub>

```rust {#cell-manifest-claimant file="src/cell_manifest.rs"}
/// What a cell that claims is obliged to read and may bid
/// (`claim-settlement` §9), as its own manifest declares it.
#[derive(Debug, Clone, PartialEq, Deserialize)]
pub struct DeclaredClaimant {
    /// The interpretation kinds this cell may bid, each with its
    /// polarities and product. A claim outside them is malformed.
    #[serde(default)]
    pub kinds: Vec<DeclaredClaimedKind>,
    /// How far back the obligation reaches.
    #[serde(default)]
    pub horizon: DeclaredHorizon,
    /// Prose for a renderer, when the claimant's turn is a completion.
    #[serde(default)]
    pub brief: Option<String>,
}

/// One kind a claimant may bid, with the polarities it uses and what a
/// settling bid of that kind carries.
#[derive(Debug, Clone, PartialEq, Deserialize)]
pub struct DeclaredClaimedKind {
    /// The interpretation kind uri — open namespace, cell-minted.
    pub kind: String,
    /// The polarities this claimant uses on this kind, from the closed
    /// claim vocabulary. A claimant that abstains and one that never
    /// does are different obligations against the same entries.
    #[serde(default)]
    pub polarities: Vec<String>,
    /// Where the consumer vocabulary a settling bid of this kind writes
    /// in is defined. Absent on a kind whose settlement implies no
    /// consumer action. It names the set; it does not admit anything.
    #[serde(default)]
    pub product: Option<String>,
    /// The fields a settling bid of this kind may carry. Empty admits
    /// no product, which is the honest reading of a kind that declared
    /// none — and the reason a kind that settles into a vocabulary has
    /// to say which of its predicates it writes.
    #[serde(default)]
    pub products: Vec<DeclaredProductDescriptor>,
}

/// One field a settling bid may carry, as `claim-settlement`'s product
/// contract spells it and as the domain program checks it.
#[derive(Debug, Clone, PartialEq, Deserialize)]
pub struct DeclaredProductDescriptor {
    /// The predicate the bid writes. A product naming one no descriptor
    /// declares is malformed.
    pub predicate: String,
    /// The value type that predicate takes: `text`, `boolean`,
    /// `integer`, `number`, `record` or `entity_ref`. The closed set is
    /// the domain program's, which is what checks it.
    pub value_type: String,
    /// Whether a settling bid must carry it.
    #[serde(default)]
    pub required: bool,
}

/// Which entries a claimant is obliged to read.
#[derive(Debug, Clone, Copy, PartialEq, Default, Deserialize)]
#[serde(rename_all = "snake_case")]
pub enum DeclaredHorizon {
    /// Unsettled entries, plus those the fold settled within the
    /// recency this installation configures. The default, and what a
    /// manifest that says nothing gets.
    #[default]
    Default,
    /// Every entry that ever arrived. Only the owner widens to this.
    All,
    /// Unsettled entries, plus those settled within this many days —
    /// a cell overriding the installation's recency for itself.
    Days(u32),
}
```

## A view's own commands

A bound key fires a command id. The shell answers its own `shell.*` ids;
a command only a view's guest understands, such as the agents list's
`agents.seat_next`, is declared in that view's manifest
(`x0k:architecture/surfaces/malleable-ui-runtime`, "A view's own
commands"). The shell delivers it to the mounted guest, so a guest command
needs a manifest line and a key mapping, never a host rebuild.

An entry is exact (`id`) or takes an argument after its prefix (`prefix`,
with `argument` saying what the text is), each with a `description` the
help shows. A view's commands live under its own name: every id and prefix
starts with `<view>.`. A manifest that declares one outside it, or under
`shell.`, is refused at load naming the command, so two views never claim
one command and no view shadows the shell's.

<a name="chunk-cell-manifest-commands"></a><sub>[`src/cell_manifest.rs`](../../crates/x0k-cell-manifest/src/cell_manifest.rs) · `#cell-manifest-commands`</sub>

```rust {#cell-manifest-commands file="src/cell_manifest.rs"}
/// One command a view's guest answers: exact, or taking the text after
/// its prefix as an argument.
#[derive(Debug, Clone, PartialEq, Eq, Deserialize)]
#[serde(untagged)]
pub enum DeclaredCommand {
    Exact { id: String, #[serde(default)] description: String },
    Parameterized { prefix: String, argument: String, #[serde(default)] description: String },
}

impl DeclaredCommand {
    /// The id or prefix it is declared by.
    pub fn name(&self) -> &str {
        match self {
            DeclaredCommand::Exact { id, .. } => id,
            DeclaredCommand::Parameterized { prefix, .. } => prefix,
        }
    }

    /// When `invoked` is this command, its argument: `Some(None)` for an
    /// exact command, `Some(Some(text))` for the text after a prefix.
    pub fn matches(&self, invoked: &str) -> Option<Option<String>> {
        match self {
            DeclaredCommand::Exact { id, .. } => (id == invoked).then_some(None),
            DeclaredCommand::Parameterized { prefix, .. } => invoked.strip_prefix(prefix.as_str()).map(|rest| Some(rest.to_string())),
        }
    }
}

impl CellManifest {
    /// The argument `invoked` carries when this view declares it, or none
    /// when the view does not answer it.
    pub fn command(&self, invoked: &str) -> Option<Option<String>> {
        self.commands.iter().find_map(|command| command.matches(invoked))
    }

    fn check_commands(&self) -> Result<()> {
        check_declared_commands(&self.view, &self.commands)
    }
}

/// Refuse a command `view` declares outside its own name: what every
/// reader of a view manifest checks, the shell's included.
pub fn check_declared_commands(view: &str, commands: &[DeclaredCommand]) -> Result<()> {
    let own = format!("{view}.");
    for command in commands {
        let name = command.name();
        if !name.starts_with(&own) || name.starts_with("shell.") {
            return Err(anyhow!("the command {name} is not under the view's own name {own}"));
        }
    }
    Ok(())
}

#[cfg(test)]
mod command_tests {
    use super::*;
    use serde_json::json;

    fn view(commands: Value) -> Result<CellManifest> {
        parse_manifest_value(json!({
            "view": "agents",
            "binding": {"slot": "agents.list", "surface": {"kind": "name", "name": "agent-sessions"}, "source": {}},
            "commands": commands
        }))
    }

    #[test]
    fn a_declared_command_is_matched_with_its_argument() {
        let manifest = view(json!([
            {"id": "agents.seat_next", "description": "Next seat"},
            {"prefix": "agents.select:", "argument": "session id"}
        ])).unwrap();
        assert_eq!(manifest.command("agents.seat_next"), Some(None));
        assert_eq!(manifest.command("agents.select:s1"), Some(Some("s1".into())));
        assert_eq!(manifest.command("agents.seat_prev"), None, "a command the view does not declare");
    }

    #[test]
    fn a_command_outside_the_views_own_name_is_refused_by_name() {
        for name in ["shell.toggle_garden", "fleet.next", "agentsx.next"] {
            let error = view(json!([{"id": name}])).unwrap_err();
            assert!(format!("{error:#}").contains(name), "{name}: {error:#}");
        }
    }
}
```

Loading is two passes over one text: the typed binding, then the
declared query lifted off the raw source. The query's vocabulary belongs
to the host, not to the binding schema, so it can only be read as JSON
here.

<a name="chunk-cell-manifest-load"></a><sub>[`src/cell_manifest.rs`](../../crates/x0k-cell-manifest/src/cell_manifest.rs) · `#cell-manifest-load`</sub>

```rust {#cell-manifest-load file="src/cell_manifest.rs"}
/// Read one cell manifest. The declared query is lifted from the raw
/// source object because its vocabulary is the host's, not
/// `ProjectionSource`'s (`surface-data-binding.md`).
pub fn load_manifest_file(path: &Path) -> Result<CellManifest> {
    let text = std::fs::read_to_string(path)
        .with_context(|| format!("reading cell manifest {}", path.display()))?;
    let raw: Value = serde_json::from_str(&text)
        .with_context(|| format!("parsing cell manifest {}", path.display()))?;
    parse_manifest_value(raw)
        .with_context(|| format!("parsing cell manifest {}", path.display()))
}

/// Parse and validate one already-read manifest value.
pub fn parse_manifest_value(raw: Value) -> Result<CellManifest> {
    let mut manifest: CellManifest = serde_json::from_value(raw.clone())?;
    let query = &raw["binding"]["source"]["query"];
    manifest.feed = query.get("tool").and_then(Value::as_str).map(|tool| DeclaredFeed {
        tool: tool.to_string(),
        rows_at: query.get("rows_at").and_then(Value::as_str).map(str::to_string),
    });
    for set in &mut manifest.vocabulary {
        set.cell = manifest.view.clone();
    }
    manifest.settle_bindings()?;
    manifest.reconciliation_routes()?;
    manifest.check_commands()?;
    manifest.check_never_journaled()?;
    Ok(manifest)
}

/// Resolve `<dir>/<cell>.json`. A missing file names the directory it
/// looked in — the commonest failure is a caller pointed at the wrong
/// config root, not a typo'd cell.
pub fn load_manifest(dir: &Path, cell: &str) -> Result<CellManifest> {
    let path = dir.join(format!("{cell}.json"));
    if !path.is_file() {
        return Err(anyhow!("no cell manifest {} in {}", cell, dir.display()));
    }
    load_manifest_file(&path)
}
```

### A write route reads the host's own store

A fold route's read binds one of three ways (`ReadSetBindingPolicy`), and
a manifest seldom says which. Unstated, a write route binds `durable` and a
read route `explicit_or_durable`, settled here from the verb's operation.
A write route is any verb the manifest does not declare `read_only`, since
a host runs every such verb as a turn. A write verb's read is therefore the
host's own: a caller that names a declared key or the set's read instant
is refused at `read_authority`, and no caller can hand a write a fabricated
or stale read. A read route keeps the caller's door for hermetic replay and
captured reads, which commit nothing.

A write route may still state another binding, `host_authenticated` for a
trusted loader or `explicit_or_durable`, but only with a
`binding_reason`. A manifest that states one without a reason does not
load. The parse leaves every fold read settled, and a host that reads one
route's declaration on its own settles it with `settle_binding`, so a host
reads `ReadSetDeclaration::policy` and never the default. A declaration
nothing settled, one built in code, binds `durable`.

A fold may build more than the declared keys from its read: triage derives
its proposals, grants and six other collections from the one `claims`
read, and would spread a `read_set` argument over them. A key the host does
not bind is one the host cannot refuse unless the route names it, so a
route names those in `derives`. Under a binding that refuses the caller, a
body holding one is refused by name before the read
(`ReadSetDeclaration::supplied_derived`), exactly as a declared key is.

An operation that happens, or reads, as of an instant takes it as an input
named `now`, an RFC 3339 string. Whether one does is read from its input
schema in one place, [`takes_now`], by the cell host that stamps a write's
instant and by a reader that states a read's.

<a name="chunk-cell-manifest-bindings"></a><sub>[`src/cell_manifest.rs`](../../crates/x0k-cell-manifest/src/cell_manifest.rs) · `#cell-manifest-bindings`</sub>

```rust {#cell-manifest-bindings file="src/cell_manifest.rs"}
/// The input an operation states the instant it happens, or reads, as of
/// under.
pub const NOW: &str = "now";

/// Whether an operation whose input schema is `input_schema` takes the
/// instant it happens, or reads, as of: the schema names [`NOW`] a string.
pub fn takes_now(input_schema: &Value) -> bool {
    input_schema["properties"][NOW]["type"] == "string"
}

impl crate::binding::ReadSetDeclaration {
    /// The first key of `derives` that `fields` holds, when this read's
    /// binding refuses the caller: a body that would stand in for what the
    /// fold derives from the host's read.
    pub fn supplied_derived(&self, fields: &serde_json::Map<String, Value>) -> Option<&str> {
        if !self.policy().refuses_caller() {
            return None;
        }
        self.derives.iter().map(String::as_str).find(|key| fields.contains_key(*key))
    }

    /// The refusal of a body whose `fields` hold a key of `derives`, in the words
    /// every host answers it with.
    pub fn derived_refusal(&self, fields: &serde_json::Map<String, Value>) -> Option<String> {
        self.supplied_derived(fields).map(|key| format!(
            "read_authority: {key} is derived from the host's read of {}, and a caller cannot supply it", self.set))
    }
}

impl CellManifest {
    /// Whether the manifest declares `verb`'s operation `read_only`. Any
    /// other verb writes: a host runs it as a turn.
    pub fn declares_read_only(&self, verb: &str) -> bool {
        self.operations.iter().any(|operation| operation.verb == verb && operation.side_effect == "read_only")
    }

    /// Whether the manifest declares `verb` a read that reads as of an
    /// instant its caller states: `read_only`, with an input `now`
    /// ([`takes_now`]). The cell host stamps `now` on a write only, so a
    /// reader of such a verb states it itself.
    pub fn reads_as_of_now(&self, verb: &str) -> bool {
        self.operations.iter().any(|operation| operation.verb == verb && operation.side_effect == "read_only" && takes_now(&operation.input_schema))
    }

    /// Settle every fold route's read binding (`settle_binding`).
    fn settle_bindings(&mut self) -> Result<()> {
        use crate::binding::IntentAction;
        let read_only: std::collections::BTreeSet<String> = self.binding.intents.iter()
            .map(|route| route.kind.clone()).filter(|kind| self.declares_read_only(kind)).collect();
        for route in &mut self.binding.intents {
            let IntentAction::Fold { reads: Some(reads), .. } = &mut route.action else { continue };
            settle_binding(reads, !read_only.contains(&route.kind))
                .with_context(|| format!("the route {}", route.kind))?;
        }
        Ok(())
    }
}

/// Settle one fold read's binding on a route that `writes` or only reads:
/// unstated, `durable` on a write and `explicit_or_durable` on a read. A
/// write that states another binding states why, or it is refused. A read
/// that names no set names host reads and nothing a set would answer.
pub fn settle_binding(reads: &mut crate::binding::ReadSetDeclaration, writes: bool) -> Result<()> {
    use crate::binding::ReadSetBindingPolicy;
    let set_shaped = !reads.keys.is_empty() || reads.lookup || reads.about.is_some() || !reads.narrow.is_empty();
    if reads.set.is_empty() && (set_shaped || reads.host.is_empty()) {
        return Err(anyhow!("a read that names no set reads host reads alone: it names at least one, \
             and no keys, lookup, about or narrowing, which only a set answers"));
    }
    let stated_why = reads.binding_reason.as_deref().is_some_and(|why| !why.trim().is_empty());
    match reads.binding {
        None => reads.binding = Some(if writes { ReadSetBindingPolicy::Durable }
            else { ReadSetBindingPolicy::ExplicitOrDurable }),
        Some(ReadSetBindingPolicy::Durable) => {}
        Some(_) if writes && !stated_why => return Err(anyhow!(
            "a write route binds its read other than durable and states no binding_reason: \
             a write verb reads the host's own store unless its manifest says why not")),
        Some(_) => {}
    }
    Ok(())
}
```

Two routes over one read are the case that pins it: a queue the manifest
declares `read_only` and an approval it declares a write. Unstated, the
approval binds `durable` and the queue `explicit_or_durable`. Stated
`explicit_or_durable` without a reason, the manifest is refused and the
error names the approval; with a reason, both keep the caller's door. A
route the manifest gives no operation is a write.

A read may name no set: a verb whose fold needs only what the host reads
for it (the resources cell's connector readings) states its host reads and
nothing else, and the host binds them without reading the store. Keys, a
lookup, an `about` or a narrowing beside no set is refused at parse, as is
a read naming neither a set nor a host read.

<a name="chunk-test-settled-bindings"></a><sub>[`src/cell_manifest.rs`](../../crates/x0k-cell-manifest/src/cell_manifest.rs) · `#test-settled-bindings`</sub>

```rust {#test-settled-bindings file="src/cell_manifest.rs"}
#[cfg(test)]
mod binding_tests {
    use super::*;
    use crate::binding::{IntentAction, ReadSetBindingPolicy};
    use serde_json::json;

    fn cell(reads: Value) -> Value {
        json!({
            "view": "triage", "binding": {
                "slot": "triage.surface", "source": {},
                "surface": {"kind": "seed", "name": "triage"},
                "intents": [
                    {"kind": "triage.queue", "action": {"action": "fold", "reads": reads}},
                    {"kind": "triage.approve", "action": {"action": "fold", "reads": reads}},
                    {"kind": "triage.unlisted", "action": {"action": "fold",
                     "reads": {"set": "claims", "keys": ["claims"]}}}
                ]
            },
            "operations": [
                {"verb": "triage.queue", "side_effect": "read_only", "description": "the queue"},
                {"verb": "triage.approve", "side_effect": "non_idempotent", "description": "approve one"}
            ]
        })
    }

    fn policy(manifest: &CellManifest, kind: &str) -> Option<ReadSetBindingPolicy> {
        manifest.binding.intents.iter().find(|route| route.kind == kind)
            .and_then(|route| match &route.action {
                IntentAction::Fold { reads: Some(reads), .. } => reads.binding,
                _ => None,
            })
    }

    #[test]
    fn an_unstated_binding_is_durable_on_a_write_route_and_explicit_or_durable_on_a_read_route() {
        let manifest = parse_manifest_value(cell(json!({"set": "claims", "keys": ["claims"]}))).unwrap();
        assert_eq!(policy(&manifest, "triage.approve"), Some(ReadSetBindingPolicy::Durable));
        assert_eq!(policy(&manifest, "triage.unlisted"), Some(ReadSetBindingPolicy::Durable));
        assert_eq!(policy(&manifest, "triage.queue"), Some(ReadSetBindingPolicy::ExplicitOrDurable));
    }

    #[test]
    fn a_read_naming_no_set_names_host_reads_and_nothing_a_set_answers() {
        let host_only = parse_manifest_value(cell(json!({"host": ["connector_readings"]}))).unwrap();
        assert_eq!(policy(&host_only, "triage.queue"), Some(ReadSetBindingPolicy::ExplicitOrDurable));
        for refused in [json!({"keys": ["claims"], "host": ["connector_readings"]}), json!({}),
                        json!({"host": ["connector_readings"], "lookup": true})] {
            let error = parse_manifest_value(cell(refused.clone())).unwrap_err();
            assert!(format!("{error:#}").contains("names no set"), "{refused}: {error:#}");
        }
    }

    #[test]
    fn a_write_route_binds_other_than_durable_only_with_a_reason() {
        let refused = parse_manifest_value(cell(json!({"set": "claims", "keys": ["claims"],
            "binding": "explicit_or_durable"}))).unwrap_err();
        assert!(refused.to_string().contains("triage.approve"), "{refused}");
        let reasoned = parse_manifest_value(cell(json!({"set": "claims", "keys": ["claims"],
            "binding": "explicit_or_durable", "binding_reason": "replays a recorded read"}))).unwrap();
        assert_eq!(policy(&reasoned, "triage.approve"), Some(ReadSetBindingPolicy::ExplicitOrDurable));
        assert_eq!(policy(&reasoned, "triage.queue"), Some(ReadSetBindingPolicy::ExplicitOrDurable));
    }

    #[test]
    fn a_derived_key_in_a_writes_body_is_named_and_one_in_a_reads_is_not() {
        let manifest = parse_manifest_value(cell(json!({"set": "claims", "keys": ["claims"],
            "derives": ["proposals", "read_set"]}))).unwrap();
        let reads = |kind: &str| manifest.binding.intents.iter().find(|route| route.kind == kind)
            .and_then(|route| match &route.action {
                IntentAction::Fold { reads: Some(reads), .. } => Some(reads.clone()),
                _ => None,
            }).unwrap();
        let forged = json!({"proposal": "p", "read_set": {"proposals": []}});
        assert_eq!(reads("triage.approve").supplied_derived(forged.as_object().unwrap()), Some("read_set"));
        assert_eq!(reads("triage.approve").supplied_derived(json!({"proposal": "p"}).as_object().unwrap()), None);
        assert_eq!(reads("triage.queue").supplied_derived(forged.as_object().unwrap()), None, "a read keeps the caller's door");
    }
}
```

## Data-binding tests

The bindings section is authored data, so its tests pin the serde shape
the same way the world tests do: a `SurfaceDataBinding` round-trips
through JSON carrying both `SurfaceRef` modes and all three
`IntentAction` tags, and a `SurfaceBindingManifest` with a binding that
omits `intents` (and a source that omits `params`) parses to the empty
defaults — the discipline that lets a hand-authored manifest stay
terse.

<a name="chunk-data-binding-tests"></a><sub>[`src/binding.rs`](../../crates/x0k-cell-manifest/src/binding.rs) · `#data-binding-tests`</sub>

```rust {#data-binding-tests file="src/binding.rs"}
#[cfg(test)]
mod data_binding_tests {
    use super::*;

    #[test]
    fn surface_data_binding_json_round_trips() {
        let binding = SurfaceDataBinding {
            leaves: Vec::new(),
            slot: "files.library".into(),
            surface: Some(SurfaceRef::Name {
                name: "files-browser".into(),
            }),
            source: ProjectionSource {
                projection: "catalog.files".into(),
                params: BTreeMap::from([
                    ("facet".into(), "all".into()),
                    ("selection".into(), String::new()),
                ]),
                ..Default::default()
            },
            intents: vec![
                IntentRoute {
                    kind: "files.select".into(),
                    action: IntentAction::Reproject {
                        slot: "files.library".into(),
                        bind: BTreeMap::from([("uri".into(), "selection".into())]),
                    },
                },
                IntentRoute {
                    kind: "files.materialize".into(),
                    action: IntentAction::HostOp {
                        op: "catalog.materialize_file".into(),
                    },
                },
                IntentRoute {
                    kind: "files.release_bytes".into(),
                    action: IntentAction::Declared,
                },
            ],
        };
        let json = serde_json::to_string(&binding).expect("serialize");
        // The action tag mirrors `Source`/`SurfaceRef`'s tagged shape.
        assert!(json.contains("\"action\":\"reproject\""), "got {json}");
        assert!(json.contains("\"action\":\"host_op\""), "got {json}");
        assert!(json.contains("\"action\":\"declared\""), "got {json}");
        assert!(json.contains("\"kind\":\"name\""), "surface ref tagged: {json}");
        let back: SurfaceDataBinding = serde_json::from_str(&json).expect("deserialize");
        assert_eq!(binding, back);

        // The Hash surface mode carries the same tagged shape.
        let hashed = SurfaceRef::Hash { hash: "abc123".into() };
        let hj = serde_json::to_string(&hashed).expect("serialize");
        assert!(hj.contains("\"kind\":\"hash\""), "got {hj}");

        // A cell its cog serves declares no surface: the key is absent both ways.
        let cog_served: SurfaceDataBinding =
            serde_json::from_str(r#"{"slot":"intent.plan","source":{"projection":""}}"#).expect("no surface");
        assert_eq!(cog_served.surface, None);
        assert!(!serde_json::to_string(&cog_served).expect("serialize").contains("surface"));
    }

    /// A page view is a manifest like any other: `{"kind":"page"}` names no
    /// module, round-trips, and its document rides in the source's params.
    #[test]
    fn a_page_surface_names_no_module_and_takes_its_document_from_the_source() {
        let binding: SurfaceDataBinding = serde_json::from_str(
            r#"{"slot":"spec.page","surface":{"kind":"page"},"source":{"params":{"document_uri":"x0k:design/markup-mode"}}}"#,
        )
        .expect("a page binding parses");
        assert_eq!(binding.surface, Some(SurfaceRef::Page {}));
        assert_eq!(binding.source.params.get("document_uri").map(String::as_str), Some("x0k:design/markup-mode"));
        let json = serde_json::to_string(&binding.surface).expect("serialize");
        assert_eq!(json, r#"{"kind":"page"}"#, "nothing but the kind travels");
    }

    #[test]
    fn binding_manifest_default_sections_parse() {
        // A binding that omits `intents` and a source that omits `params`
        // parse to the empty defaults — a hand-authored manifest stays terse.
        let manifest: SurfaceBindingManifest = serde_json::from_str(
            r#"{"bindings":[{"slot":"files.library","surface":{"kind":"name","name":"files-browser"},"source":{"projection":"catalog.files"}}]}"#,
        )
        .expect("manifest without intents/params");
        assert_eq!(manifest.bindings.len(), 1);
        assert!(manifest.bindings[0].intents.is_empty());
        assert!(manifest.bindings[0].source.params.is_empty());

        // An empty manifest (no `bindings`) is the default.
        let empty: SurfaceBindingManifest = serde_json::from_str("{}").expect("empty manifest");
        assert!(empty.bindings.is_empty());
    }
}
```


### Selection is independent of shared reads

A queue and a settlement route sharing one read declaration are the
counterexample that pins this boundary. These tests use only manifest
values; loading a declaration performs no inference or store read.

<a name="chunk-test-reconciliation-selection"></a><sub>[`src/cell_manifest.rs`](../../crates/x0k-cell-manifest/src/cell_manifest.rs) · `#test-reconciliation-selection`</sub>

```rust {#test-reconciliation-selection file="src/cell_manifest.rs"}
#[cfg(test)]
mod reconciliation_tests {
    use super::*;
    use serde_json::json;

    fn manifest() -> CellManifest {
        serde_json::from_value(json!({
            "view": "triage", "binding": {
                "slot": "triage.surface", "source": {},
                "surface": {"kind": "seed", "name": "triage"},
                "intents": [
                    {"kind": "triage.queue", "action": {"action": "fold",
                     "reads": {"set": "claims", "keys": ["claims"]}}},
                    {"kind": "triage.settle", "action": {"action": "fold",
                     "reads": {"set": "claims", "keys": ["claims"]}}},
                    {"kind": "owner.action", "action": {"action": "declared"}}
                ]
            },
            "caller_inputs": {"triage.queue": [], "triage.settle": ["entry", "kind"]}
        })).unwrap()
    }


    #[test]
    fn a_cell_converges_unless_its_manifest_says_leased() {
        assert_eq!(manifest().write_mode, WriteMode::Converging);
        let mut leased = serde_json::to_value(json!({"view": "triage", "binding": {"slot": "triage.surface", "source": {},
            "surface": {"kind": "seed", "name": "triage"}, "intents": []}})).unwrap();
        leased["write_mode"] = json!("leased");
        assert_eq!(serde_json::from_value::<CellManifest>(leased.clone()).unwrap().write_mode, WriteMode::Leased);
        leased["write_mode"] = json!("sometimes");
        assert!(serde_json::from_value::<CellManifest>(leased).is_err(), "a mode no host knows is refused");
    }

    /// The descriptor half of the manifest: what a face projects from,
    /// carried as data so a face can be generated where the cell's crate
    /// is not (`cell-substrate` §8, "What the manifest carries").
    #[test]
    fn operations_carry_the_descriptor_a_face_renders() {
        let cell: CellManifest = serde_json::from_value(serde_json::json!({
            "view": "triage",
            "binding": {
                "slot": "triage.surface",
                "surface": {"kind": "seed", "name": "triage"},
                "source": {"projection": "triage.queue"},
                "intents": [{"kind": "triage.queue", "action": {"action": "fold"}}]
            },
            "operations": [{
                "verb": "triage.queue",
                "side_effect": "read_only",
                "description": "the proposals awaiting a decision",
                "input_schema": {
                    "type": "object",
                    "properties": {
                        "limit": {"type": "integer", "description": "how many rows"},
                        "producer": {"type": "string"}
                    },
                    "required": ["producer"]
                }
            }]
        })).unwrap();

        assert_eq!(cell.operations.len(), 1);
        let op = &cell.operations[0];
        assert_eq!(op.verb, "triage.queue");
        assert_eq!(op.side_effect, "read_only");
        assert_eq!(op.description, "the proposals awaiting a decision");

        // The schema is the MCP `inputSchema` value, carried through rather
        // than re-modelled: a face hands it to a caller unchanged.
        assert_eq!(op.input_schema["properties"]["limit"]["type"], "integer");
        assert_eq!(op.input_schema["required"][0], "producer");

        // An operation that declares no schema means "no arguments", which
        // is the empty object schema and not `null` — a face renders it.
        let bare_op: CellManifest = serde_json::from_value(serde_json::json!({
            "view": "triage",
            "binding": {
                "slot": "s", "surface": {"kind": "seed", "name": "triage"},
                "source": {"projection": "p"}, "intents": []
            },
            "operations": [{"verb": "triage.policies", "side_effect": "read_only",
                            "description": "every adopted policy"}]
        })).unwrap();
        assert_eq!(bare_op.operations[0].input_schema["type"], "object");
        assert!(bare_op.operations[0].input_schema["properties"].as_object().unwrap().is_empty());

        // The block is optional: a manifest that declares no operations
        // parses, because the migration lands cell by cell.
        let bare = manifest();
        assert!(bare.operations.is_empty());
    }


    /// The descriptor and the route are siblings and must agree: an
    /// operation naming a verb the binding does not route is a face
    /// promising something no host can reach, which is the defect the
    /// route law exists to stop.
    #[test]
    fn an_operation_names_a_routed_verb() {
        let cell: CellManifest = serde_json::from_value(serde_json::json!({
            "view": "triage",
            "binding": {
                "slot": "triage.surface",
                "surface": {"kind": "seed", "name": "triage"},
                "source": {"projection": "triage.queue"},
                "intents": [{"kind": "triage.queue", "action": {"action": "fold"}}]
            },
            "operations": [
                {"verb": "triage.queue", "side_effect": "read_only", "description": "routed"},
                {"verb": "triage.invented", "side_effect": "read_only",
                 "description": "routed by nothing"}
            ]
        })).unwrap();

        let routed: Vec<&str> =
            cell.binding.intents.iter().map(|route| route.kind.as_str()).collect();
        let stranded: Vec<&str> = cell
            .operations
            .iter()
            .map(|op| op.verb.as_str())
            .filter(|verb| !routed.contains(verb))
            .collect();
        assert_eq!(
            stranded,
            vec!["triage.invented"],
            "an operation whose verb no route names is reachable by no host",
        );
    }


    #[test]
    fn reads_alone_never_select_behavior() {
        let mut cell = manifest();
        assert!(cell.reconciliation_routes().unwrap().is_empty());
        cell.reconciliation.push("triage.queue".into());
        let routes = cell.reconciliation_routes().unwrap();
        assert_eq!(routes.len(), 1);
        assert_eq!(routes[0].kind, "triage.queue");
    }

    #[test]
    fn owner_choices_and_unknown_inputs_are_refused() {
        let mut cell = manifest();
        cell.reconciliation = vec!["triage.settle".into()];
        assert!(cell.reconciliation_routes().unwrap_err().to_string().contains("requires caller"));
        cell.reconciliation = vec!["triage.queue".into()];
        cell.caller_inputs.clear();
        assert!(cell.reconciliation_routes().unwrap_err().to_string().contains("unknown caller"));
    }

    #[test]
    fn missing_non_fold_and_duplicate_selections_are_refused() {
        for kind in ["missing", "owner.action"] {
            let mut cell = manifest();
            cell.reconciliation.push(kind.into());
            assert!(cell.reconciliation_routes().is_err());
        }
        let mut cell = manifest();
        cell.reconciliation = vec!["triage.queue".into(); 2];
        assert!(cell.reconciliation_routes().is_err());
    }
}
```

The declaration admits a host action without manufacturing an owner
choice. Equal read sets can share view maintenance while retaining distinct
permissions to act on the resulting view.

### One set, one shape

A set's registration is facts about the set, and any manifest that declares
the set states them, whichever cell's route reads it first. So two manifests
declaring one set are two writers of one registration. For the concepts that
is loud when it goes wrong: two fold rules for one predicate leave the
registration holding two values, and the binding refuses. The set's own two
facts are not loud.
`x0kdecl:vocabulary-set/read-set-shape` is last-writer-wins and
`x0kdecl:vocabulary-set/read-set-type` is first-writer-wins, so a second
manifest that states a different shape or type is not refused. Whichever
statement the rule picks becomes the set's shape for every reader, silently.
A host states only the facts a set is missing, so the owner's older shape is
never restated to win it back.

The claims set is the case that made this a test. `sci` declares it because
sci's fold writes claims, and its block once restated a narrower shape than
the one `triage`, the set's reader, depends on. That shape had no class key
and no JSON-object members. Stated after triage's, it would have taken the
class split out of every triage read. `sci` now states no shape for a set it
does not read. The rule the test holds every shipped manifest to is the one
that makes the hazard impossible rather than unlikely: every manifest that
declares a set declares the same read-set type, and either the same shape or
none.

The test reads each manifest's `vocabulary` block by itself, so a manifest
whose other sections this crate does not model still has its declarations
checked.

<a name="chunk-test-shipped-vocabulary"></a><sub>[`src/cell_manifest.rs`](../../crates/x0k-cell-manifest/src/cell_manifest.rs) · `#test-shipped-vocabulary`</sub>

```rust {#test-shipped-vocabulary file="src/cell_manifest.rs"}
#[cfg(test)]
mod shipped_vocabulary_tests {
    use super::*;

    /// Every shipped cell manifest's declared sets:
    /// `substrate/cells/<cell>/<cell>.json`, by cell.
    fn shipped_declarations() -> Vec<(String, Vec<DeclaredVocabulary>)> {
        let cells = std::path::PathBuf::from(std::env::var_os("CARGO_MANIFEST_DIR").expect("cargo sets CARGO_MANIFEST_DIR when it runs a test")).join("../../../cells");
        let mut shipped = Vec::new();
        for entry in std::fs::read_dir(&cells).expect("the shipped cells directory") {
            let dir = entry.expect("a cells entry").path();
            let Some(cell) = dir.file_name().and_then(|name| name.to_str()) else { continue };
            let path = dir.join(format!("{cell}.json"));
            if !path.is_file() {
                continue;
            }
            let raw: Value = serde_json::from_str(&std::fs::read_to_string(&path).unwrap())
                .unwrap_or_else(|error| panic!("{}: {error}", path.display()));
            let declared: Vec<DeclaredVocabulary> = match raw.get("vocabulary") {
                Some(block) => serde_json::from_value(block.clone())
                    .unwrap_or_else(|error| panic!("{}: {error}", path.display())),
                None => Vec::new(),
            };
            shipped.push((cell.to_string(), declared));
        }
        shipped.sort_by(|a, b| a.0.cmp(&b.0));
        shipped
    }

    #[cfg(feature = "x0k-checkout")]
    #[test]
    fn every_manifest_declaring_a_set_states_one_type_and_one_shape_or_none() {
        let shipped = shipped_declarations();
        assert!(
            shipped.iter().any(|(cell, sets)| cell == "triage" && !sets.is_empty()),
            "the walk found no shipped declarations: {:?}",
            shipped.iter().map(|(cell, _)| cell).collect::<Vec<_>>(),
        );
        let mut types: BTreeMap<&str, Vec<(&str, &str)>> = BTreeMap::new();
        let mut shapes: BTreeMap<&str, Vec<(&str, &Value)>> = BTreeMap::new();
        for (cell, sets) in &shipped {
            for declared in sets {
                types.entry(&declared.set).or_default().push((cell, &declared.read_set_type));
                if let Some(shape) = &declared.read_set_shape {
                    shapes.entry(&declared.set).or_default().push((cell, shape));
                }
            }
        }
        for (set, stated) in &types {
            assert!(
                stated.windows(2).all(|pair| pair[0].1 == pair[1].1),
                "`{set}` is declared with different read-set types, and the first writer's \
                 wins for every reader: {stated:?}",
            );
        }
        for (set, stated) in &shapes {
            assert!(
                stated.windows(2).all(|pair| pair[0].1 == pair[1].1),
                "`{set}` is declared with different shapes, and the last writer's wins for \
                 every reader: {stated:?}. A manifest that does not read the set states none.",
            );
        }
    }

    #[test]
    fn declared_wasm_cog_parses_and_validates_path_and_sha256() {
        let parsed: DeclaredCog = serde_json::from_str(
            r#"{"module": "ext/worker.wasm", "sha256": "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef", "metering": "epoch"}"#,
        ).expect("wasm cog parses");
        assert_eq!(parsed, DeclaredCog::Wasm {
            module: "ext/worker.wasm".into(),
            sha256: Some("0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef".into()),
            metering: Some(CogMetering::Epoch),
        });
        assert!(parsed.validate().is_ok());

        let default_fuel: DeclaredCog = serde_json::from_str(r#"{"module": "worker.wasm"}"#).expect("minimal wasm cog parses");
        assert_eq!(default_fuel, DeclaredCog::Wasm { module: "worker.wasm".into(), sha256: None, metering: None });
        assert!(default_fuel.validate().is_ok());

        let traversal: DeclaredCog = serde_json::from_str(r#"{"module": "../escape.wasm"}"#).expect("parses");
        assert!(traversal.validate().is_err());

        let bad_hash: DeclaredCog = serde_json::from_str(r#"{"module": "ok.wasm", "sha256": "not-hex"}"#).expect("parses");
        assert!(bad_hash.validate().is_err());
    }
}
```
