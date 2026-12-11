# The edges a host supplies: the registry's storage

```turtle folio:document
implementation:malleable-runtime\/host-supplied a x0k:Implementation ;
    x0k:status "draft" ;
    x0k:summary "The edges a host supplies: the registry's storage." ;
    x0k:concerns "cells", "edges", "host", "embedded" ;
    x0k:cites implementation:malleable-runtime\/cell-cogs ;
    x0k:implements architecture:core-and-edges ;
    x0k:motivatedBy intent:8a6b543c-109c-00ad-53bc-828fc360b426 ;
    folio:tangleCrate "crates/x0k-cell-hosting" ;
    folio:tangleRoot "src/host_supplied.rs" .
```

Haliwell runs inside x0kd, beside it as the execution host, and embedded in
an embedding application. An edge that touches the world reaches it
only through what the host it runs in hands it: on arca, the host reads the
accounts on the machine; on the Mac app, the app hands its own; under a
test or a surface's fixture, a recorded one. So the host supplies the edge,
and the cell host reads what was supplied.

This is the storage of the host-supplied edge registry (`S10d`, step d):
one value per service id, set once when the host starts. It is also a
supplier of the host's handler table (`x0k:architecture/core-and-edges`
§9.2, `x0k:implementation/platform/handler-table`): a service supplied with
its operations' handlers, as the agent edge is (`supply_handled`), offers
one entry per operation, each a `Dispatcher` with the operation's own
declaration. A value supplied without handlers (`supply`) is read back by
its type and offers no entry.

- A service is supplied once. A second supply for the same id is refused,
  naming it, and the first holds, its entries included.
- What is supplied is read back by its type. A read asking another type
  than the one supplied answers nothing, as an unsupplied service does, and
  whoever reads it refuses by name.
- A table filled from what the host supplied answers each supplied
  operation through its handler, and names every supplied service as an
  interface of this supplier.

x0kd fills one of its own at start and registers it as the process's
(`register_process`), whether an execution host runs beside it or x0kd
keeps its cells' cogs itself. A core reads the one it was handed
(`x0k::supply_through`) or else the process's (`x0k::host_supplied`), and
its query path reads what was supplied there, never through a Haliwell, so
a carried cell's read in x0kd reaches the agent edge in both modes. A
Haliwell holds its supply shared (`Haliwell::under_supplied`), and the
process's Haliwell is built over the process's supply, so x0kd keeping its
own cogs holds one table, read by its queries and its cogs alike.

<a name="chunk-host-supplied-hosting"></a><sub>[`src/host_supplied.rs`](../../crates/x0k-cell-hosting/src/host_supplied.rs) · `#host-supplied-hosting`</sub>

```rust {#host-supplied-hosting file="src/host_supplied.rs"}
//! The edges a host supplies, by service id: the host-supplied edge
//! registry's storage, and a supplier of the host's handler table
//! (`corpora/x0k/implementation/malleable-runtime/host-supplied.md`).

use std::any::Any;
use std::collections::BTreeMap;
use std::sync::{Arc, Mutex, OnceLock, PoisonError};

use crate::handler_table::{Handler, Offered, Supplied, Supplier, SupplyRefused};

/// The service id the world cell's manifest declares for stage derivation.
pub const STAGES_SERVICE_ID: &str = "stages";

/// The name what a host was supplied fills a handler table under.
pub const HOST_SUPPLIED: &str = "the edges the host was supplied";

/// One service as it was supplied: the value read back by its type, and
/// the handler of each operation it serves.
struct Supply {
    edge: Arc<dyn Any + Send + Sync>,
    entries: Vec<Offered<'static>>,
}

/// What each service id was supplied with, set once at host start.
#[derive(Default)]
pub struct HostSupplied {
    edges: Mutex<BTreeMap<String, Supply>>,
}

/// What this process's host was supplied, when it registered it.
static PROCESS: OnceLock<Arc<HostSupplied>> = OnceLock::new();

impl HostSupplied {
    /// Make `supplied` this process's. The first holds: `false`, changing
    /// nothing, when one was registered before.
    pub fn register_process(supplied: Arc<HostSupplied>) -> bool {
        PROCESS.set(supplied).is_ok()
    }

    /// What this process's host was supplied, when it registered it.
    pub fn process() -> Option<Arc<HostSupplied>> {
        PROCESS.get().cloned()
    }
}

/// A second supply for a service already supplied.
#[derive(Debug, thiserror::Error)]
#[error("the host already supplied the {0} edge; the first supply holds")]
pub struct Resupplied(pub String);

impl HostSupplied {
    /// Supply `service` with `edge`, once, serving no operation itself.
    pub fn supply<T: Any + Send + Sync>(&self, service: &str, edge: T) -> Result<(), Resupplied> {
        self.supply_handled(service, edge, Vec::new())
    }

    /// Supply `service` with `edge`, once, and `entries`, the handler of
    /// each operation it serves.
    pub fn supply_handled<T: Any + Send + Sync>(&self, service: &str, edge: T, entries: Vec<Offered<'static>>)
        -> Result<(), Resupplied> {
        let mut edges = self.edges.lock().unwrap_or_else(PoisonError::into_inner);
        if edges.contains_key(service) {
            return Err(Resupplied(service.into()));
        }
        edges.insert(service.into(), Supply { edge: Arc::new(edge), entries });
        Ok(())
    }

    /// What `service` was supplied with, when it was supplied as a `T`.
    pub fn supplied<T: Any + Clone>(&self, service: &str) -> Option<T> {
        let edges = self.edges.lock().unwrap_or_else(PoisonError::into_inner);
        edges.get(service).and_then(|supply| supply.edge.downcast_ref::<T>()).cloned()
    }
}

/// What a host was supplied is a supplier of its handler table: one entry
/// per operation a supplied service's handlers serve.
impl Supplier for HostSupplied {
    fn name(&self) -> String {
        HOST_SUPPLIED.to_string()
    }

    fn supplied(&self) -> Result<Vec<Offered<'_>>, SupplyRefused> {
        let edges = self.edges.lock().unwrap_or_else(PoisonError::into_inner);
        Ok(edges.values().flat_map(|supply| supply.entries.iter()).map(|entry| Supplied { operation: entry.operation.clone(),
            declaration: entry.declaration, binding: entry.binding.clone(), handler: entry.handler.clone() as Handler<'_> }).collect())
    }

    fn interfaces(&self) -> Vec<String> {
        self.edges.lock().unwrap_or_else(PoisonError::into_inner).keys().cloned().collect()
    }
}

#[cfg(test)]
mod tests {
    use super::*;
    use crate::handler_table::HandlerTable;
    use x0k_runtime_contract::{
        dispatch, Binding, Datum, Declaration, Dispatcher, Effect, EffectCeiling, EffectResult, Failure, Grant, OperationId,
        Refusal,
    };

    #[test]
    fn a_service_is_supplied_once_and_read_back_by_its_type() {
        let supplied = HostSupplied::default();
        supplied.supply("agent", Arc::new(7_u32)).expect("the first supply is taken");
        let again = supplied.supply("agent", Arc::new(8_u32)).expect_err("a second supply is refused");
        assert!(again.to_string().contains("agent"), "the refusal names the service: {again}");
        assert_eq!(supplied.supplied::<Arc<u32>>("agent").as_deref(), Some(&7), "the first supply holds");
        assert_eq!(supplied.supplied::<Arc<String>>("agent"), None, "another type reads nothing");
        assert_eq!(supplied.supplied::<Arc<u32>>("clock"), None, "an unsupplied service reads nothing");
    }

    /// A handler that answers with the number it was supplied.
    struct Answers(u32);

    impl Dispatcher for Answers {
        fn declaration_of(&self, _: &OperationId) -> Option<Declaration> {
            Some(Declaration::read())
        }

        fn binding_of(&self, _: &OperationId) -> Option<Binding> {
            None
        }

        fn handle(&mut self, _: Effect<'_>, _: Option<&Binding>) -> Result<EffectResult, Failure> {
            Ok(EffectResult::of(Datum::Text(self.0.to_string())))
        }
    }

    fn entry(name: &str, answer: u32) -> Offered<'static> {
        Supplied { operation: OperationId::parse(name).expect("an operation"), declaration: Declaration::read(), binding: None,
            handler: Arc::new(Mutex::new(Answers(answer))) as Handler<'static> }
    }

    #[test]
    fn a_table_filled_from_what_the_host_supplied_answers_each_supplied_operation() {
        let supplied = HostSupplied::default();
        supplied.supply_handled("agent", Arc::new(7_u32), vec![entry("agent/list", 7)]).expect("the first supply is taken");
        supplied.supply_handled("agent", Arc::new(8_u32), vec![entry("agent/list", 8), entry("agent/read", 8)])
            .expect_err("a second supply is refused, its entries with it");
        supplied.supply("clock", Arc::new(9_u32)).expect("a value without handlers is supplied");
        let mut table = HandlerTable::filled(&[&supplied]);
        let mut asked = |name: &str| {
            let operation = OperationId::parse(name).expect("an operation");
            let grant = Grant::of(vec![operation.clone()], EffectCeiling::ReadOnly);
            dispatch(&mut table, &grant, Effect::of(&operation, &Datum::Null)).map(|done| done.answer.value)
        };
        assert_eq!(asked("agent/list"), Ok(Datum::Text("7".into())), "the first supply's handler answers");
        assert_eq!(asked("agent/read"), Err(Failure::Refused(Refusal::Unbound(OperationId::parse("agent/read").expect("op")))),
            "the refused supply added no entry");
        assert_eq!(supplied.interfaces(), ["agent", "clock"], "every supplied service is this supplier's interface");
        assert_eq!(supplied.supplied::<Arc<u32>>("agent").as_deref(), Some(&7), "and still reads back by its type");
    }
}
```

<a name="chunk-host-supplied"></a><sub>`../x0k-operations/src/operations/host_supplied.rs` · `#host-supplied`</sub>

```rust {#host-supplied file="../x0k-operations/src/operations/host_supplied.rs"}
//! Re-exports [`HostSupplied`] from `x0k-cell-hosting` alongside the
//! `Haliwell` forwarding methods and edge-supply extension traits
//! (`corpora/x0k/implementation/malleable-runtime/host-supplied.md`).

use std::any::Any;
use std::sync::Arc;

use x0k_cell_hosting::handler_table::Offered;
pub use x0k_cell_hosting::host_supplied::{HostSupplied, Resupplied, HOST_SUPPLIED, STAGES_SERVICE_ID};

pub use super::agent_edge::hub::SupplyAgentHub;
pub use super::agent_edge::SupplyAgent;
use super::cell_dispatch::ServiceEdge;
#[cfg(not(target_arch = "wasm32"))]
pub use super::fs_edge::SupplyFs;
pub use super::durable_work_edge::SupplyDurableWork;
pub use super::host_load_edge::SupplyHostLoad;
pub use super::memory_x0k_edges::SupplyMemory;
#[cfg(not(target_arch = "wasm32"))]
pub use super::memory_x0k_edges::SupplyMemoryOver;
use super::haliwell::Haliwell;

/// Supply the world stage-runner edge to a [`HostSupplied`] table.
pub trait SupplyStages {
    /// Supply the world stage-runner edge, once. Hosts that carry `x0k-stages-edge`
    /// (`x0k-haliwell`, `x0k-cell`) supply it here so `x0k-operations` and `x0kd`
    /// link no world crate.
    fn supply_stages(&self, edge: Arc<dyn ServiceEdge + Send + Sync>) -> Result<(), Resupplied>;
}

impl SupplyStages for HostSupplied {
    fn supply_stages(&self, edge: Arc<dyn ServiceEdge + Send + Sync>) -> Result<(), Resupplied> {
        self.supply(STAGES_SERVICE_ID, edge)
    }
}

impl Haliwell {
    /// Supply `service` with `edge` for the cells this host incarnates, once.
    pub fn supply<T: Any + Send + Sync>(&self, service: &str, edge: T) -> Result<(), Resupplied> {
        self.supplied.supply(service, edge)
    }

    /// Supply `service` with `edge` and the handler of each operation it
    /// serves, once.
    pub fn supply_handled<T: Any + Send + Sync>(&self, service: &str, edge: T, entries: Vec<Offered<'static>>)
        -> Result<(), Resupplied> {
        self.supplied.supply_handled(service, edge, entries)
    }

    /// What `service` was supplied with, when it was supplied as a `T`.
    pub fn supplied<T: Any + Clone>(&self, service: &str) -> Option<T> {
        self.supplied.supplied(service)
    }

    /// What this host was supplied, as a supplier of a handler table.
    pub fn host_supplied(&self) -> &HostSupplied {
        &self.supplied
    }
}
```
