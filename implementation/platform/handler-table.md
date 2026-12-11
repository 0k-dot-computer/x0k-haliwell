# The handler table: one supplied handler per operation

```turtle folio:document
implementation:platform\/handler-table a x0k:Implementation ;
    x0k:status "draft" ;
    x0k:summary "A host's handler table maps each operation a cell may perform, spelled interface/op, to one supplied handler that meets the runtime contract's Dispatcher, with the operation's declaration and the binding its handler records. Suppliers fill it. Two suppliers claiming one operation leave that operation unsupplied and named as conflicting, with both suppliers, and every other entry is served. An entry keeps each binding an unsettled effect still names until the host releases it, so can_bind answers for a superseded binding. The table names no x0kd, so an embedder fills it the same way." ;
    x0k:concerns "execution-host", "edges", "embedding", "dispatch" ;
    x0k:cites architecture:core-and-edges,
        implementation:platform\/cell-hosting,
        implementation:malleable-runtime\/service-contract ;
    x0k:motivatedBy intent:1ee7c72f-76d9-5fa6-b48f-afa8484963fc ;
    folio:tangleCrate "crates/x0k-cell-hosting" ;
    folio:tangleRoot "src/handler_table.rs" .
```

A host serves a cell's effects through handlers it is handed
(`x0k:architecture/core-and-edges` §9). This chapter is the first slice
of §9.1 and §9.2: the table those handlers live in, and the trait its
suppliers fill it through. It adopts two known patterns, as §9 does: a
Plan 9 process namespace, which binds the names a process may use to
the services behind them, and a dependency-injection container, which
holds one provider per requested type, registered once at start. An
entry here is an operation, its declaration, its binding and a handler
that meets the runtime contract's `Dispatcher`, the one effect contract
every edge's handler meets.

The table lives in `x0k-cell-hosting` because it names no x0kd: an x0k
node fills it from x0kd's built-in services, and an embedding application
fills it from its own (§9.6). Its first readers are in
`x0k-operations`: `MountTable` holds its mounts as entries, and
`HostServices` supplies its thirteen built-in services through it
(`x0k:implementation/malleable-runtime/service-contract`).

## What holds

- **One entry per operation.** `HandlerTable::filled` asks each supplier
  for its entries and keeps one per operation. The table's declarations
  are its entries' declarations; it keeps no second list.
- **Two claims leave the operation unsupplied.** When two suppliers claim
  one operation, the table holds no entry for it. `conflict` names the
  operation and both suppliers, a request of it is refused as
  conflicting, naming both, and every other entry is served.
- **A supplier that cannot supply leaves only its own operations out.**
  Its refusal is kept by name (`unsupplied`), a request on an interface
  it names as its own (`interfaces`) is refused as not supplied, naming
  it and why, and the host serves the entries the other suppliers gave.
- **A replaced binding stays bindable while an unsettled effect names
  it.** A supplier replaces its own entry with `replace`; the binding the
  entry had is kept, and `can_bind` answers for it, until the host
  releases it with `release`. A new request binds the entry's current
  binding.
- **A request reaches its entry's handler.** The table is itself a
  `Dispatcher`: a request of an operation with no entry is refused as
  conflicting or not supplied where the table knows why, else as
  unbound, and `dispatch()` asks it why (`why_absent`). The declaration, the binding and `can_bind` are the entry's;
  every other method is the entry's handler's, held under that entry's
  lock.

Checked by the tests at the end of this chapter, each red first against a
table that kept the first claim, dropped the kept binding, or failed a
whole fill on one supplier's refusal.

## The entry and the supplier

A handler is shared, so the table and a supplier that keeps it can both
hold it, and the contract's handling takes it mutably, so each is held
under a lock of its own. The lifetime lets a supplier hand out handlers
that borrow from it: `MountTable` mounts edges it borrows. A table's
handlers are any `Dispatcher` by default; a table whose entries are all
one kind of handler names that kind, so its owner can read an entry's
handler back as what it is, as `MountTable` reads back the edge an entry
asks.

<a name="chunk-handler-table-types"></a><sub>[`src/handler_table.rs`](../../crates/x0k-cell-hosting/src/handler_table.rs) · `#handler-table-types`</sub>

```rust {#handler-table-types}
//! A host's handler table: one supplied handler per operation, filled by
//! its suppliers (`corpora/x0k/implementation/platform/handler-table.md`).

use std::collections::BTreeMap;
use std::fmt;
use std::marker::PhantomData;
use std::sync::{Arc, Mutex, PoisonError};

use x0k_runtime_contract::{
    shape, ArgumentPlaces, Binding, Declaration, Dispatcher, Effect, EffectResult, EdgeFailure, Failure, Grant,
    Handled, OperationId, Pending, Probed, Refusal,
};

/// A supplied handler, shared by the table and whoever supplied it.
pub type Handler<'a> = Arc<Mutex<dyn Dispatcher + Send + 'a>>;

/// An entry a supplier offers, its handler any `Dispatcher`.
pub type Offered<'a> = Supplied<dyn Dispatcher + Send + 'a>;

/// One operation a supplier serves: its declaration, the binding its
/// handler records (`None` for a handler that is part of the host), and
/// the handler.
pub struct Supplied<H: ?Sized> {
    pub operation: OperationId,
    pub declaration: Declaration,
    pub binding: Option<Binding>,
    pub handler: Arc<Mutex<H>>,
}

/// What fills a host's handler table: a named source of entries, such as
/// a node's built-in services, a tenant's mounts, the roster's cells or an
/// embedder's own edges.
pub trait Supplier {
    /// The supplier's name, as a conflict or a refusal names it.
    fn name(&self) -> String;

    /// The entries this supplier serves, or why it serves none now.
    fn supplied(&self) -> Result<Vec<Offered<'_>>, SupplyRefused>;

    /// The interfaces this supplier serves, so a request on one of them
    /// while it serves nothing is refused as not supplied, naming it.
    fn interfaces(&self) -> Vec<String> {
        Vec::new()
    }
}

/// Why a supplier serves no entries now: its own error.
#[derive(Debug)]
pub struct SupplyRefused(pub Box<dyn std::error::Error + Send + Sync>);

impl<E: std::error::Error + Send + Sync + 'static> From<E> for SupplyRefused {
    fn from(error: E) -> Self {
        SupplyRefused(Box::new(error))
    }
}

impl fmt::Display for SupplyRefused {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(f, "{}", self.0)
    }
}

/// An operation two suppliers claimed, which the table therefore does not
/// supply: the first claim's supplier and the one that met it.
#[derive(Clone, Debug, PartialEq, Eq)]
pub struct Conflict {
    pub operation: OperationId,
    pub suppliers: (String, String),
}

impl fmt::Display for Conflict {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(f, "{} is claimed by {} and by {}, so this host supplies neither", self.operation, self.suppliers.0,
            self.suppliers.1)
    }
}

struct Entry<H: ?Sized> {
    supplier: String,
    declaration: Declaration,
    binding: Option<Binding>,
    /// Bindings a replacement superseded, kept while an unsettled effect
    /// may still name one.
    kept: Vec<Binding>,
    handler: Arc<Mutex<H>>,
}

/// A host's handler table: one supplied entry per operation, each
/// answered by a handler of kind `H`.
pub struct HandlerTable<'a, H: ?Sized + 'a = dyn Dispatcher + Send + 'a> {
    entries: BTreeMap<OperationId, Entry<H>>,
    conflicts: BTreeMap<OperationId, Conflict>,
    unsupplied: Vec<(String, SupplyRefused)>,
    /// Each interface a supplier that supplied nothing serves, with that
    /// supplier's place in `unsupplied`.
    unserved: BTreeMap<String, usize>,
    borrows: PhantomData<&'a ()>,
}

impl<'a, H: ?Sized + 'a> Default for HandlerTable<'a, H> {
    fn default() -> Self {
        HandlerTable { entries: BTreeMap::new(), conflicts: BTreeMap::new(), unsupplied: Vec::new(), unserved: BTreeMap::new(),
            borrows: PhantomData }
    }
}
```

## Filling the table

A fill asks every supplier once. A claim on an operation already
claimed by another supplier removes the entry and records the conflict;
a third claim on a conflicting operation leaves the first two named.
A second claim is a conflict whoever makes it, the same supplier
included, which the conflict then names twice: a supplier changes its own
entry only through `replace`, which keeps the binding it supersedes.

<a name="chunk-handler-table-fill"></a><sub>[`src/handler_table.rs`](../../crates/x0k-cell-hosting/src/handler_table.rs) · `#handler-table-fill`</sub>

```rust {#handler-table-fill}
impl<'a> HandlerTable<'a> {
    /// The table `suppliers` fill: one entry per operation one of them
    /// alone claims.
    pub fn filled(suppliers: &[&'a dyn Supplier]) -> HandlerTable<'a> {
        let mut table = HandlerTable::new();
        for supplier in suppliers {
            match supplier.supplied() {
                Ok(entries) => {
                    for entry in entries {
                        table.supply(&supplier.name(), entry);
                    }
                }
                Err(why) => {
                    tracing::warn!(event_type = "handler_table.unsupplied", supplier = %supplier.name(), why = %why,
                        "a supplier supplied nothing: its operations are refused as not supplied");
                    for interface in supplier.interfaces() {
                        table.unserved.entry(interface).or_insert(table.unsupplied.len());
                    }
                    table.unsupplied.push((supplier.name(), why));
                }
            }
        }
        table
    }
}

impl<'a, H: ?Sized + 'a> HandlerTable<'a, H> {
    pub fn new() -> HandlerTable<'a, H> {
        HandlerTable::default()
    }

    /// Add `entry`, claimed by `supplier`: kept when nothing else claims
    /// its operation, else the operation is left as conflicting.
    pub fn supply(&mut self, supplier: &str, entry: Supplied<H>) {
        let operation = entry.operation;
        if self.conflicts.contains_key(&operation) {
            return;
        }
        if let Some(held) = self.entries.get(&operation) {
            let conflict = Conflict { operation: operation.clone(), suppliers: (held.supplier.clone(), supplier.to_string()) };
            tracing::warn!(event_type = "handler_table.conflict", %conflict, "two suppliers claim one operation");
            self.entries.remove(&operation);
            self.conflicts.insert(operation, conflict);
            return;
        }
        self.entries.insert(operation, Entry { supplier: supplier.to_string(), declaration: entry.declaration,
            binding: entry.binding, kept: Vec::new(), handler: entry.handler });
    }

    /// Replace `supplier`'s own entry for `entry`'s operation. The binding
    /// it had stays bindable until [`Self::release`]. `false`, changing
    /// nothing, when the operation is not `supplier`'s.
    pub fn replace(&mut self, supplier: &str, entry: Supplied<H>) -> bool {
        let Some(held) = self.entries.get_mut(&entry.operation).filter(|held| held.supplier == supplier) else {
            return false;
        };
        if let Some(old) = held.binding.take().filter(|old| entry.binding.as_ref() != Some(old) && !held.kept.contains(old)) {
            held.kept.push(old);
        }
        held.declaration = entry.declaration;
        held.binding = entry.binding;
        held.handler = entry.handler;
        true
    }

    /// Let `binding` of `operation` go, once no unsettled effect names it.
    pub fn release(&mut self, operation: &OperationId, binding: &Binding) {
        if let Some(held) = self.entries.get_mut(operation) {
            held.kept.retain(|kept| kept != binding);
        }
    }
}
```

## Reading the table

<a name="chunk-handler-table-read"></a><sub>[`src/handler_table.rs`](../../crates/x0k-cell-hosting/src/handler_table.rs) · `#handler-table-read`</sub>

```rust {#handler-table-read}
impl<'a, H: ?Sized + 'a> HandlerTable<'a, H> {
    /// Every operation supplied, with its declaration.
    pub fn operations(&self) -> impl Iterator<Item = (&OperationId, Declaration)> + use<'_, 'a, H> {
        self.entries.iter().map(|(operation, entry)| (operation, entry.declaration))
    }

    /// Whether `operation` has an entry.
    pub fn supplies(&self, operation: &OperationId) -> bool {
        self.entries.contains_key(operation)
    }

    /// The supplier whose entry serves `operation`.
    pub fn supplier_of(&self, operation: &OperationId) -> Option<&str> {
        self.entries.get(operation).map(|entry| entry.supplier.as_str())
    }

    /// Why `operation` is not supplied, when two suppliers claimed it.
    pub fn conflict(&self, operation: &OperationId) -> Option<&Conflict> {
        self.conflicts.get(operation)
    }

    /// Every supplier that supplied nothing, with why.
    pub fn unsupplied(&self) -> &[(String, SupplyRefused)] {
        &self.unsupplied
    }

    /// What `read` reads of the handler that answers `operation`, held
    /// under its lock.
    pub fn read_handler<R>(&self, operation: &OperationId, read: impl FnOnce(&H) -> R) -> Option<R> {
        self.handler(operation).map(|handler| read(&locked_handler(handler)))
    }

    fn handler(&self, operation: &OperationId) -> Option<&Arc<Mutex<H>>> {
        self.entries.get(operation).map(|entry| &entry.handler)
    }

    fn handled(&self, operation: &OperationId) -> Result<&Arc<Mutex<H>>, Failure> {
        self.handler(operation).ok_or_else(|| Failure::Refused(self.absent(operation)))
    }

    /// Why `operation` has no entry: two suppliers claimed it, the supplier
    /// that serves its interface supplied nothing, or nothing serves it.
    fn absent(&self, operation: &OperationId) -> Refusal {
        if let Some(conflict) = self.conflicts.get(operation) {
            return Refusal::Conflicting { operation: operation.clone(), suppliers: conflict.suppliers.clone() };
        }
        match self.unserved.get(operation.interface()).map(|at| &self.unsupplied[*at]) {
            Some((supplier, why)) => Refusal::NotSupplied { operation: operation.clone(), supplier: supplier.clone(),
                why: why.to_string() },
            None => Refusal::Unbound(operation.clone()),
        }
    }
}

/// `handler`, locked; a handler whose last holder panicked is still the
/// handler.
fn locked_handler<H: ?Sized>(handler: &Arc<Mutex<H>>) -> std::sync::MutexGuard<'_, H> {
    handler.lock().unwrap_or_else(PoisonError::into_inner)
}

impl<'a, H: ?Sized + Dispatcher + 'a> Dispatcher for HandlerTable<'a, H> {
    fn declaration_of(&self, operation: &OperationId) -> Option<Declaration> {
        self.entries.get(operation).map(|entry| entry.declaration)
    }

    fn why_absent(&self, operation: &OperationId) -> Refusal {
        self.absent(operation)
    }

    fn binding_of(&self, operation: &OperationId) -> Option<Binding> {
        self.entries.get(operation).and_then(|entry| entry.binding.clone())
    }

    fn can_bind(&self, operation: &OperationId, recorded: &Binding) -> bool {
        self.entries.get(operation).is_some_and(|entry| entry.binding.as_ref() == Some(recorded) || entry.kept.contains(recorded))
    }

    fn program_of(&self, operation: &OperationId) -> Option<Grant> {
        self.handler(operation).and_then(|handler| locked_handler(handler).program_of(operation))
    }

    fn reads_of(&self, request: &Effect<'_>) -> Vec<String> {
        self.handler(request.operation).map(|handler| locked_handler(handler).reads_of(request)).unwrap_or_default()
    }

    fn argument_places(&self, operation: &OperationId) -> ArgumentPlaces {
        self.handler(operation).map(|handler| locked_handler(handler).argument_places(operation)).unwrap_or_default()
    }

    fn shape_of(&self, operation: &OperationId) -> shape::DeclaredShapes {
        self.handler(operation).map(|handler| locked_handler(handler).shape_of(operation)).unwrap_or_default()
    }

    fn bounded_arguments(&self, request: &Effect<'_>) -> Vec<(String, String)> {
        self.handler(request.operation).map(|handler| locked_handler(handler).bounded_arguments(request)).unwrap_or_default()
    }

    fn handle(&mut self, request: Effect<'_>, binding: Option<&Binding>) -> Result<EffectResult, Failure> {
        let handler = self.handled(request.operation)?;
        locked_handler(handler).handle(request, binding)
    }

    fn probe(&mut self, request: Effect<'_>, binding: Option<&Binding>) -> Result<Probed, Failure> {
        let handler = self.handled(request.operation)?;
        locked_handler(handler).probe(request, binding)
    }

    fn start(&mut self, request: Effect<'_>, binding: Option<&Binding>) -> Result<Handled, Failure> {
        let handler = self.handled(request.operation)?;
        locked_handler(handler).start(request, binding)
    }

    fn settle(&mut self, pending: &Pending) -> Result<Handled, Failure> {
        let handler = self.handled(&pending.operation)?;
        locked_handler(handler).settle(pending)
    }

    fn withdraw(&mut self, pending: &Pending) -> EdgeFailure {
        match self.handler(&pending.operation) {
            Some(handler) => locked_handler(handler).withdraw(pending),
            None => EdgeFailure::NotPerformed(self.absent(&pending.operation).to_string()),
        }
    }
}
```

## A reader's view: the grant wrapper

Each path that performs a cell's effects reads the table through a
**grant wrapper** of its own (`x0k:architecture/core-and-edges` §9.3): a
view that answers only the entries its reader's grant names. `granted`
makes one over a table by reference, so a wrapper never holds an entry
the table does not hold. It is itself a `Dispatcher`. What an entry
declares, its binding, shapes and reads, is the table's answer, so
`dispatch()` admits a request through a wrapper as it would through the
table. Reaching the entry's handler is the grant's: a request of an
operation the grant does not name is refused as not granted, naming the
operation, and no handler is asked; `operations` and `read_handler` show
only what the grant names. An operation the grant names and the table
does not supply is refused as the table refuses it. The
boundary check stays in `dispatch()`, which a wrapper passes through
unchanged; the wrapper only narrows what that check can reach.

The source cogs' services are the first reader
(`x0k:implementation/malleable-runtime/cell-cogs`): each declared service
reads the host's mount table through a wrapper under the grant the
cell's manifest holds on that service.

<a name="chunk-handler-table-granted"></a><sub>[`src/handler_table.rs`](../../crates/x0k-cell-hosting/src/handler_table.rs) · `#handler-table-granted`</sub>

```rust {#handler-table-granted}
/// One reader's view of a table: the entries `grant` names, and no other.
pub struct Granted<'t, 'a, H: ?Sized + 'a = dyn Dispatcher + Send + 'a> {
    table: &'t HandlerTable<'a, H>,
    reader: &'t str,
    grant: &'t Grant,
}

impl<'a, H: ?Sized + 'a> HandlerTable<'a, H> {
    /// The view of this table `reader` reads under `grant`.
    pub fn granted<'t>(&'t self, reader: &'t str, grant: &'t Grant) -> Granted<'t, 'a, H> {
        Granted { table: self, reader, grant }
    }
}

impl<'t, 'a, H: ?Sized + 'a> Granted<'t, 'a, H> {
    /// The entry of `operation`, when the grant names it.
    fn entry(&self, operation: &OperationId) -> Option<&'t Entry<H>> {
        self.grant.names(operation).then(|| self.table.entries.get(operation)).flatten()
    }

    /// Every operation the grant names that the table supplies, with its
    /// declaration.
    pub fn operations(&self) -> impl Iterator<Item = (&'t OperationId, Declaration)> + use<'_, 't, 'a, H> {
        self.table.operations().filter(|(operation, _)| self.grant.names(operation))
    }

    /// What `read` reads of the handler that answers `operation`, when the
    /// grant names it.
    pub fn read_handler<R>(&self, operation: &OperationId, read: impl FnOnce(&H) -> R) -> Option<R> {
        self.entry(operation).map(|entry| read(&locked_handler(&entry.handler)))
    }

    fn handled(&self, operation: &OperationId) -> Result<&'t Arc<Mutex<H>>, Failure> {
        if !self.grant.names(operation) {
            tracing::debug!(event_type = "handler_table.not_granted", reader = self.reader, %operation,
                "a reader asked an operation its grant does not name");
            return Err(Failure::Refused(Refusal::NotGranted(operation.clone())));
        }
        self.table.handled(operation)
    }
}

/// What an entry declares is the table's to say; reaching its handler is
/// the grant's.
impl<'t, 'a, H: ?Sized + Dispatcher + 'a> Dispatcher for Granted<'t, 'a, H> {
    fn declaration_of(&self, operation: &OperationId) -> Option<Declaration> {
        self.table.declaration_of(operation)
    }

    fn why_absent(&self, operation: &OperationId) -> Refusal {
        self.table.absent(operation)
    }

    fn binding_of(&self, operation: &OperationId) -> Option<Binding> {
        self.table.binding_of(operation)
    }

    fn can_bind(&self, operation: &OperationId, recorded: &Binding) -> bool {
        self.table.can_bind(operation, recorded)
    }

    fn program_of(&self, operation: &OperationId) -> Option<Grant> {
        self.table.program_of(operation)
    }

    fn reads_of(&self, request: &Effect<'_>) -> Vec<String> {
        self.table.reads_of(request)
    }

    fn argument_places(&self, operation: &OperationId) -> ArgumentPlaces {
        self.table.argument_places(operation)
    }

    fn shape_of(&self, operation: &OperationId) -> shape::DeclaredShapes {
        self.table.shape_of(operation)
    }

    fn bounded_arguments(&self, request: &Effect<'_>) -> Vec<(String, String)> {
        self.table.bounded_arguments(request)
    }

    fn handle(&mut self, request: Effect<'_>, binding: Option<&Binding>) -> Result<EffectResult, Failure> {
        locked_handler(self.handled(request.operation)?).handle(request, binding)
    }

    fn probe(&mut self, request: Effect<'_>, binding: Option<&Binding>) -> Result<Probed, Failure> {
        locked_handler(self.handled(request.operation)?).probe(request, binding)
    }

    fn start(&mut self, request: Effect<'_>, binding: Option<&Binding>) -> Result<Handled, Failure> {
        locked_handler(self.handled(request.operation)?).start(request, binding)
    }

    fn settle(&mut self, pending: &Pending) -> Result<Handled, Failure> {
        locked_handler(self.handled(&pending.operation)?).settle(pending)
    }

    fn withdraw(&mut self, pending: &Pending) -> EdgeFailure {
        match self.handled(&pending.operation) {
            Ok(handler) => locked_handler(handler).withdraw(pending),
            Err(failure) => EdgeFailure::NotPerformed(failure.to_string()),
        }
    }
}
```

## The gate

The tests fill a table from fixture suppliers in memory, as an embedder
would.

<a name="chunk-handler-table-tests"></a><sub>[`src/handler_table.rs`](../../crates/x0k-cell-hosting/src/handler_table.rs) · `#handler-table-tests`</sub>

```rust {#handler-table-tests}
#[cfg(test)]
mod tests {
    use super::*;
    use x0k_runtime_contract::{dispatch, Datum, EffectCeiling};

    /// A handler that answers every request with its supplier's name.
    struct Says(&'static str);

    impl Dispatcher for Says {
        fn declaration_of(&self, _: &OperationId) -> Option<Declaration> {
            Some(read())
        }

        fn binding_of(&self, _: &OperationId) -> Option<Binding> {
            None
        }

        fn handle(&mut self, _: Effect<'_>, _: Option<&Binding>) -> Result<EffectResult, Failure> {
            Ok(EffectResult::of(Datum::Text(self.0.into())))
        }
    }

    fn read() -> Declaration {
        Declaration::read()
    }

    fn pin(artifact: &str) -> Binding {
        Binding { artifact: artifact.into(), interface: "ledger".into(), admission: "roster".into() }
    }

    fn op(name: &str) -> OperationId {
        OperationId::parse(name).expect("an operation")
    }

    /// A supplier of `operations`, each answered with its name, or one
    /// that cannot supply when `operations` is `None`.
    struct Fixture(&'static str, Option<&'static [&'static str]>);

    impl Supplier for Fixture {
        fn name(&self) -> String {
            self.0.to_string()
        }

        fn supplied(&self) -> Result<Vec<Offered<'_>>, SupplyRefused> {
            let operations = self.1.ok_or_else(|| std::io::Error::other(format!("{} did not start", self.0)))?;
            Ok(operations.iter().map(|name| Supplied { operation: op(name), declaration: read(), binding: None,
                handler: Arc::new(Mutex::new(Says(self.0))) as Handler<'_> }).collect())
        }

        /// A supplier that cannot supply serves the `mail` interface.
        fn interfaces(&self) -> Vec<String> {
            match self.1 {
                Some(operations) => operations.iter().map(|name| op(name).interface().to_string()).collect(),
                None => vec!["mail".to_string()],
            }
        }
    }

    fn answer(table: &mut HandlerTable<'_>, name: &str) -> Result<Datum, Failure> {
        let operation = op(name);
        let grant = Grant::of(vec![operation.clone()], EffectCeiling::ReadOnly);
        dispatch(table, &grant, Effect::of(&operation, &Datum::Null)).map(|done| done.answer.value)
    }

    #[test]
    fn two_suppliers_claiming_one_operation_leave_it_refused_naming_both_and_the_rest_served() {
        let (node, embedder) = (Fixture("node", Some(&["storage/read", "clock/now"])), Fixture("embedder", Some(&["clock/now", "mail/send"])));
        let mut table = HandlerTable::filled(&[&node, &embedder]);
        let conflict = table.conflict(&op("clock/now")).expect("the claim is a conflict");
        assert_eq!(conflict.suppliers, ("node".to_string(), "embedder".to_string()), "it names both suppliers");
        assert!(conflict.to_string().contains("node") && conflict.to_string().contains("embedder"), "{conflict}");
        assert_eq!(answer(&mut table, "clock/now"), Err(Failure::Refused(Refusal::Conflicting { operation: op("clock/now"),
            suppliers: ("node".to_string(), "embedder".to_string()) })), "it is refused as conflicting, naming both");
        assert_eq!(answer(&mut table, "storage/read"), Ok(Datum::Text("node".into())), "the node's other entry is served");
        assert_eq!(answer(&mut table, "mail/send"), Ok(Datum::Text("embedder".into())), "and the embedder's");
    }

    #[test]
    fn a_third_claim_leaves_the_operation_refused_naming_the_first_two() {
        let (a, b, c) = (Fixture("node", Some(&["clock/now"])), Fixture("tenant", Some(&["clock/now"])),
            Fixture("embedder", Some(&["clock/now"])));
        let mut table = HandlerTable::filled(&[&a, &b, &c]);
        assert_eq!(table.conflict(&op("clock/now")).map(|conflict| conflict.suppliers.clone()),
            Some(("node".to_string(), "tenant".to_string())));
        assert_eq!(answer(&mut table, "clock/now"), Err(Failure::Refused(Refusal::Conflicting { operation: op("clock/now"),
            suppliers: ("node".to_string(), "tenant".to_string()) })));
    }

    #[test]
    fn one_supplier_claiming_an_operation_twice_is_a_conflict_too() {
        let node = Fixture("node", Some(&["clock/now", "clock/now", "storage/read"]));
        let mut table = HandlerTable::filled(&[&node]);
        assert_eq!(table.conflict(&op("clock/now")).map(|conflict| conflict.suppliers.clone()),
            Some(("node".to_string(), "node".to_string())));
        assert_eq!(answer(&mut table, "clock/now"), Err(Failure::Refused(Refusal::Conflicting { operation: op("clock/now"),
            suppliers: ("node".to_string(), "node".to_string()) })));
        assert_eq!(answer(&mut table, "storage/read"), Ok(Datum::Text("node".into())));
    }

    #[test]
    fn a_supplier_that_cannot_supply_leaves_only_its_own_operations_out() {
        let (down, up) = (Fixture("tenant", None), Fixture("node", Some(&["storage/read"])));
        let mut table = HandlerTable::filled(&[&up, &down]);
        let refused: Vec<(&str, String)> = table.unsupplied().iter().map(|(supplier, why)| (supplier.as_str(), why.to_string())).collect();
        assert_eq!(refused, [("tenant", "tenant did not start".to_string())]);
        assert_eq!(answer(&mut table, "storage/read"), Ok(Datum::Text("node".into())));
        assert_eq!(answer(&mut table, "mail/send"), Err(Failure::Refused(Refusal::NotSupplied { operation: op("mail/send"),
            supplier: "tenant".to_string(), why: "tenant did not start".to_string() })), "its own interface is refused as not supplied");
        assert_eq!(answer(&mut table, "clock/now"), Err(Failure::Refused(Refusal::Unbound(op("clock/now")))), "what no one serves is unbound");
    }

    #[test]
    fn a_superseded_binding_can_be_bound_until_it_is_released() {
        let (first, second) = (pin("roster-pin-1"), pin("roster-pin-2"));
        let operation = op("ledger/append");
        let mut table = HandlerTable::new();
        let entry = |binding: &Binding| Supplied { operation: operation.clone(), declaration: read(),
            binding: Some(binding.clone()), handler: Arc::new(Mutex::new(Says("roster"))) as Handler<'_> };
        table.supply("roster", entry(&first));
        assert!(!table.replace("tenant", entry(&second)), "only its own supplier replaces an entry");
        assert!(table.replace("roster", entry(&second)));
        assert_eq!(table.binding_of(&operation), Some(second.clone()), "a new request binds the replacement");
        assert!(table.can_bind(&operation, &first), "an unsettled effect's recorded binding still binds");
        assert!(table.can_bind(&operation, &second));
        table.release(&operation, &first);
        assert!(!table.can_bind(&operation, &first), "released, it binds no more");
    }

    #[test]
    fn a_wrapper_refuses_an_operation_its_grant_does_not_name_while_the_table_holds_it() {
        let node = Fixture("node", Some(&["storage/read", "mail/send"]));
        let table = HandlerTable::filled(&[&node]);
        let reader = Grant::of(vec![op("storage/read")], EffectCeiling::ReadOnly);
        let mut granted = table.granted("a source cog", &reader);
        let caller = Grant::of(vec![op("storage/read"), op("mail/send")], EffectCeiling::ReadOnly);
        let mut asked = |name: &str| dispatch(&mut granted, &caller, Effect::of(&op(name), &Datum::Null)).map(|done| done.answer.value);
        assert_eq!(asked("mail/send"), Err(Failure::Refused(Refusal::NotGranted(op("mail/send")))), "refused as not granted");
        assert_eq!(asked("storage/read"), Ok(Datum::Text("node".into())), "what the grant names is served");
        assert!(table.supplies(&op("mail/send")), "the table still holds the entry the wrapper excludes");
        assert_eq!(table.granted("a source cog", &reader).read_handler(&op("mail/send"), |_| ()), None, "and hands its handler to no one");
    }

    #[test]
    fn a_wrapper_adds_no_entry_the_table_does_not_hold() {
        let node = Fixture("node", Some(&["storage/read"]));
        let mut table = HandlerTable::filled(&[&node]);
        let reader = Grant::of(vec![op("storage/read"), op("clock/now")], EffectCeiling::ReadOnly);
        let granted = table.granted("a session", &reader);
        let operations: Vec<&OperationId> = granted.operations().map(|(operation, _)| operation).collect();
        assert_eq!(operations, [&op("storage/read")], "it lists only what the table supplies");
        let mut granted = table.granted("a session", &reader);
        assert_eq!(dispatch(&mut granted, &reader, Effect::of(&op("clock/now"), &Datum::Null)).map(|done| done.answer.value),
            Err(Failure::Refused(Refusal::Unbound(op("clock/now")))), "an operation the table lacks is refused as the table refuses it");
        assert_eq!(answer(&mut table, "storage/read"), Ok(Datum::Text("node".into())));
    }
}
```

<a name="chunk-handler-table-module"></a><sub>[`src/handler_table.rs`](../../crates/x0k-cell-hosting/src/handler_table.rs) · `#handler-table-module` · assembles [handler-table-types](#chunk-handler-table-types) · [handler-table-fill](#chunk-handler-table-fill) · [handler-table-read](#chunk-handler-table-read) · [handler-table-granted](#chunk-handler-table-granted) · [handler-table-tests](#chunk-handler-table-tests)</sub>

```rust {#handler-table-module file="src/handler_table.rs"}
<<handler-table-types>>

<<handler-table-fill>>

<<handler-table-read>>

<<handler-table-granted>>

<<handler-table-tests>>
```
