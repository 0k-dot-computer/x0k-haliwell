# Embedded Haliwell host: `x0k-cell-hosting::embedded`

```turtle folio:document
implementation:platform\/cell-hosting-embedded a x0k:Implementation ;
    x0k:status "draft" ;
    x0k:summary "x0k-cell-hosting::embedded: daemon-free, in-process MIT Haliwell execution host for foreign applications — combining HostSupplied, HandlerTable, ServiceGrant/EffectCeiling admission, pluggable AuthorityPolicy, NeverJournaled secret digestion, invisible local Ed25519 key custody, and dual NativeCogProgram / WasmAdapter extension execution." ;
    x0k:concerns "haliwell", "embedding", "capabilities", "wasm", "cells", "authority" ;
    x0k:motivatedBy architecture:haliwell-public-surface,
        intent:49bf0a79-da0f-8c62-db84-3dd60402933f ;
    folio:tangleCrate "crates/x0k-cell-hosting" ;
    folio:tangleRoot "src/embedded.rs" .
```

Foreign host applications embed Haliwell in-process without running `x0kd` or
requiring users to manage x0k DIDs. Each [`EmbeddedHaliwell`] instance owns
its own [`CellHost`], its own [`HostSupplied`] service table, its own
[`HeldInputs`] never-journaled digest state, and an optional pluggable
[`AuthorityPolicy`] — with no process-global singleton required.

Both compiled-in first-party extensions (`register_native`) and sandboxed
dynamic WebAssembly extensions (`load_wasm` / `hot_swap_wasm`) execute on the
same `CellHost` and reach host capabilities exclusively through the same
default-deny `GatewayEdge` (`HandlerTable` + `Grant` + `AuthorityPolicy`).

<a name="chunk-embedded-host"></a><sub>[`src/embedded.rs`](../../crates/x0k-cell-hosting/src/embedded.rs) · `#embedded-host`</sub>

```rust {#embedded-host file="src/embedded.rs"}
//! Daemon-free, in-process embeddable Haliwell execution host
//! (`corpora/x0k/implementation/platform/cell-hosting-embedded.md`).

use std::any::Any;
use std::collections::{BTreeMap, BTreeSet};
use std::path::{Path, PathBuf};
use std::sync::{Arc, Mutex, PoisonError};
use std::time::Duration;

use ed25519_dalek::SigningKey;
use tokio::sync::Mutex as AsyncMutex;
use x0k_cell_cog::host::{CellHost, CellHostRefused, NativeCogProgram};
#[cfg(feature = "wasm")]
use x0k_cell_manifest::CogMetering;
use x0k_cell_manifest::{DeclaredService, NeverJournaled};
use x0k_runtime::adapter::{EffectFailure, Instance};
use x0k_runtime::budget::Units;
use x0k_runtime::ids::{CogId, EffectName, Handle, InterfacePin, OpName, Position, Tag, Ticket};
use x0k_runtime::install::{HandlerRef, Install};
use x0k_runtime::row::AttemptResult;
use x0k_runtime::{Fault, Op, Resume, Step, Then};
use x0k_runtime_contract::{
    dispatch, Admission, ArgumentScopes, Binding, Datum, Declaration, EdgeFailure, Effect, EffectCeiling,
    Failure, Grant, OperationId,
};
use x0k_journal::CompactionStats;
use x0k_runtime_native::{EdgeHandler, InputClass, ShellJournalStats};
#[cfg(feature = "wasm")]
use x0k_runtime_wasm::{Metering, WasmEngineMode, WasmLimits};
use zeroize::Zeroize;

use crate::handler_table::{HandlerTable, Offered};
use crate::host_supplied::{HostSupplied, Resupplied};
use crate::never_journaled::{checked_under, never_journaled_key, DigestKeys, KeyRefused, NEVER_JOURNALED};

/// The private Ed25519 signing key file kept under an embedded or standalone data directory.
pub const INSTALL_KEY_FILE: &str = "standalone-key";

/// Why an embedded host's local install key could not be loaded or minted.
#[derive(Debug, thiserror::Error)]
pub enum InstallKeyError {
    #[error("failed to create private directory or key file at {path}: {source}")]
    Io { path: PathBuf, source: std::io::Error },
    #[error("install key at {path} must be 32 bytes, found {found}")]
    InvalidLength { path: PathBuf, found: usize },
}

fn create_private_dir(dir: &Path) -> std::io::Result<()> {
    std::fs::create_dir_all(dir)?;
    #[cfg(unix)]
    {
        use std::os::unix::fs::PermissionsExt;
        std::fs::set_permissions(dir, std::fs::Permissions::from_mode(0o700))?;
    }
    Ok(())
}

fn write_owner_only_atomic(path: &Path, bytes: &[u8]) -> std::io::Result<()> {
    use std::io::Write;
    let tmp = path.with_extension("tmp");
    let mut opts = std::fs::OpenOptions::new();
    opts.write(true).create(true).truncate(true);
    #[cfg(unix)]
    {
        use std::os::unix::fs::OpenOptionsExt;
        opts.mode(0o600);
    }
    let mut file = opts.open(&tmp)?;
    file.write_all(bytes)?;
    file.sync_all()?;
    drop(file);
    std::fs::rename(&tmp, path)?;
    Ok(())
}

/// Load or mint the 32-byte Ed25519 install signing key under `data_dir`.
/// Creates `data_dir` privately (`0700`) and writes the key atomically owner-only (`0600`).
pub fn load_or_mint_install_key(data_dir: &Path) -> Result<SigningKey, InstallKeyError> {
    create_private_dir(data_dir).map_err(|source| InstallKeyError::Io {
        path: data_dir.to_path_buf(),
        source,
    })?;
    let path = data_dir.join(INSTALL_KEY_FILE);
    if path.exists() {
        let mut raw = std::fs::read(&path).map_err(|source| InstallKeyError::Io {
            path: path.clone(),
            source,
        })?;
        let found = raw.len();
        let slice_res: Result<[u8; 32], _> = raw.as_slice().try_into();
        raw.zeroize();
        let mut bytes = slice_res.map_err(|_| InstallKeyError::InvalidLength {
            path: path.clone(),
            found,
        })?;
        let key = SigningKey::from_bytes(&bytes);
        bytes.zeroize();
        return Ok(key);
    }
    let mut bytes = [0u8; 32];
    rand::RngCore::fill_bytes(&mut rand::rng(), &mut bytes);
    write_owner_only_atomic(&path, &bytes).map_err(|source| {
        bytes.zeroize();
        InstallKeyError::Io { path: path.clone(), source }
    })?;
    let key = SigningKey::from_bytes(&bytes);
    bytes.zeroize();
    Ok(key)
}

/// How an [`EmbeddedHaliwell`] establishes its local cryptographic identity.
#[derive(Clone, Copy, Debug, Default, PartialEq, Eq)]
pub enum EmbeddedIdentityConfig {
    /// No identity key: never-journaled calls are refused by name.
    None,
    /// Load or mint a persistent `0700`/`0600` Ed25519 key in `data_dir` (default).
    #[default]
    InstallKey,
    /// Generate an ephemeral in-memory Ed25519 key for this host instance only.
    EphemeralKey,
}

/// Context passed to a foreign host's [`AuthorityPolicy`] before any host handler runs.
#[derive(Clone, Debug)]
pub struct AuthorityContext {
    /// Seated extension cell name requesting the capability.
    pub cell: String,
    /// Exact `/service/operation` being invoked.
    pub operation: OperationId,
    /// Declared effect properties (including `side_effect()`).
    pub declaration: Declaration,
    /// Optional per-call principal supplied by the embedding host (e.g. signer tier or SSO identity).
    pub caller_principal: Option<String>,
    /// The embedded host's own install principal (`install:<pubkey-hex>`), if keyed.
    pub install_principal: Option<String>,
}

/// Refusal returned by a host's [`AuthorityPolicy`].
#[derive(Clone, Debug, PartialEq, Eq, thiserror::Error)]
#[error("authority denied for {operation} (cell {cell}): {reason}")]
pub struct AuthorityDenied {
    pub cell: String,
    pub operation: String,
    pub reason: String,
}

/// Pluggable host-side authority gate evaluated on every extension effect before dispatch.
pub trait AuthorityPolicy: Send + Sync {
    fn check(&self, ctx: &AuthorityContext) -> Result<(), AuthorityDenied>;
}

/// Default policy admitting all effects already permitted by the extension's manifest [`Grant`].
#[derive(Clone, Copy, Debug, Default)]
pub struct AllowAllPolicy;

impl AuthorityPolicy for AllowAllPolicy {
    fn check(&self, _ctx: &AuthorityContext) -> Result<(), AuthorityDenied> {
        Ok(())
    }
}

/// Declarative capability specification for an extension hosted on [`EmbeddedHaliwell`].
#[derive(Clone, Debug)]
pub struct ExtensionSpec {
    pub name: String,
    pub services: Vec<DeclaredService>,
    pub never_journaled: NeverJournaled,
}

impl ExtensionSpec {
    pub fn new(name: impl Into<String>) -> Self {
        Self {
            name: name.into(),
            services: Vec::new(),
            never_journaled: NeverJournaled::default(),
        }
    }

    pub fn with_services(mut self, services: Vec<DeclaredService>) -> Self {
        self.services = services;
        self
    }

    pub fn with_never_journaled(mut self, never_journaled: NeverJournaled) -> Self {
        self.never_journaled = never_journaled;
        self
    }
}

/// One verb invocation directed at a seated extension on [`EmbeddedHaliwell`].
#[derive(Clone, Debug)]
pub struct VerbAsk {
    pub cell: String,
    pub call_id: String,
    pub entry: String,
    pub body: Datum,
    pub caller_principal: Option<String>,
    pub timeout: Duration,
}

impl VerbAsk {
    pub fn new(cell: impl Into<String>, call_id: impl Into<String>, entry: impl Into<String>, body: Datum) -> Self {
        Self {
            cell: cell.into(),
            call_id: call_id.into(),
            entry: entry.into(),
            body,
            caller_principal: None,
            timeout: Duration::from_secs(30),
        }
    }

    pub fn with_caller_principal(mut self, principal: impl Into<String>) -> Self {
        self.caller_principal = Some(principal.into());
        self
    }

    pub fn with_timeout(mut self, timeout: Duration) -> Self {
        self.timeout = timeout;
        self
    }
}

/// Typed refusal returned by [`EmbeddedHaliwell`] and [`HaliwellBuilder`].
#[derive(Debug, thiserror::Error)]
pub enum HostRefusal {
    #[error("embedded host I/O error: {0}")]
    Io(#[from] std::io::Error),
    #[error("embedded install key error: {0}")]
    InstallKey(#[from] InstallKeyError),
    #[error("cell host error: {0}")]
    CellHost(#[from] CellHostRefused),
    #[error("never-journaled key check failed: {0}")]
    KeyRefused(#[from] KeyRefused),
    #[error("service already supplied: {0}")]
    Resupplied(#[from] Resupplied),
    #[error("invalid extension manifest for {cell}: {reason}")]
    InvalidManifest { cell: String, reason: String },
    #[error("invalid operation id `{operation}`")]
    InvalidOperationId { operation: String },
    #[error("wasm sha256 mismatch for {cell}: expected {expected}, got {actual}")]
    HashMismatch { cell: String, expected: String, actual: String },
    #[error("wasm module refused for {cell}: {reason}")]
    WasmRefused { cell: String, reason: String },
    #[error("cell {cell} declares never_journaled inputs but host holds no identity key")]
    NeverJournaledUnkeyed { cell: String },
    #[error("extension cell `{cell}` is not seated")]
    NotSeated { cell: String },
    #[error("call to cell `{cell}` timed out after {after:?}")]
    TimedOut { cell: String, after: Duration },
    #[error("cell `{cell}` ended before replying: {reason}")]
    CallEnded { cell: String, reason: String },
}

/// Result of one turn of a compiled-in [`NativeVerbHandler`].
#[derive(Clone, Debug, PartialEq)]
pub enum NativeVerbOutcome {
    Reply(Datum),
    Call { interface: String, op: String, arg: Datum },
    Error(String),
}

/// Ergonomic trait for compiled-in first-party extensions matching `x0k-wasm-guest::VerbHandler`.
pub trait NativeVerbHandler: Send + 'static {
    fn on_verb(&mut self, entry: &str, body: Datum) -> NativeVerbOutcome;

    fn on_effect(&mut self, result: Result<Datum, EffectFailure>) -> NativeVerbOutcome {
        match result {
            Ok(v) => NativeVerbOutcome::Reply(v),
            Err(why) => NativeVerbOutcome::Error(format!("{why:?}")),
        }
    }
}

enum NativeServePhase {
    AwaitNext,
    AwaitEffect { caller: Datum },
    AwaitReplyAck,
}

struct NativeVerbInstance<H: NativeVerbHandler> {
    handler: H,
    phase: NativeServePhase,
    handles: BTreeMap<String, Handle>,
    next_ticket: Ticket,
}

impl<H: NativeVerbHandler> NativeVerbInstance<H> {
    fn issue(&mut self, interface: &str, op: &str, arg: Datum) -> Step {
        let Some(&handle) = self.handles.get(interface) else {
            return Step {
                ops: Vec::new(),
                then: Then::Faulted(Fault(format!("native cog named unknown interface `{interface}`"))),
                spent: Units::default(),
                reduce: None,
            };
        };
        let ticket = self.next_ticket;
        self.next_ticket = Ticket(self.next_ticket.0.saturating_add(1));
        Step {
            ops: vec![Op::Issue { ticket, handle, op: OpName(op.to_string()), arg }],
            then: Then::Wait { on: vec![ticket] },
            spent: Units::default(),
            reduce: None,
        }
    }

    fn apply_outcome(&mut self, caller: Datum, outcome: NativeVerbOutcome) -> Step {
        match outcome {
            NativeVerbOutcome::Reply(value) => {
                self.phase = NativeServePhase::AwaitReplyAck;
                let mut map = BTreeMap::new();
                map.insert("to".to_string(), caller);
                map.insert("value".to_string(), value);
                self.issue("Serve", "reply", Datum::Map(map))
            }
            NativeVerbOutcome::Error(msg) => {
                self.phase = NativeServePhase::AwaitReplyAck;
                let mut err = BTreeMap::new();
                err.insert("error".to_string(), Datum::Text(msg));
                let mut map = BTreeMap::new();
                map.insert("to".to_string(), caller);
                map.insert("value".to_string(), Datum::Map(err));
                self.issue("Serve", "reply", Datum::Map(map))
            }
            NativeVerbOutcome::Call { interface, op, arg } => {
                self.phase = NativeServePhase::AwaitEffect { caller };
                self.issue(&interface, &op, arg)
            }
        }
    }
}

impl<H: NativeVerbHandler> Instance for NativeVerbInstance<H> {
    fn run(&mut self, resume: Resume, _slice: &Units) -> Step {
        match resume {
            Resume::Begin | Resume::Continue | Resume::Ready { .. } => {
                self.phase = NativeServePhase::AwaitNext;
                self.issue("Serve", "next", Datum::Null)
            }
            Resume::Heard { result, .. } => {
                let phase = std::mem::replace(&mut self.phase, NativeServePhase::AwaitNext);
                match phase {
                    NativeServePhase::AwaitNext => match result {
                        Ok(effect_result) => match effect_result.value {
                            Datum::Map(mut req) => {
                                let caller = req.remove("from").unwrap_or(Datum::Null);
                                let arg = req.remove("arg").unwrap_or(Datum::Null);
                                let (entry, body) = match arg {
                                    Datum::Map(mut call) => {
                                        let entry = match call.remove("entry") {
                                            Some(Datum::Text(s)) => s,
                                            _ => String::new(),
                                        };
                                        let body = call.remove("body").unwrap_or(Datum::Null);
                                        (entry, body)
                                    }
                                    other => (String::new(), other),
                                };
                                let outcome = self.handler.on_verb(&entry, body);
                                self.apply_outcome(caller, outcome)
                            }
                            _ => self.issue("Serve", "next", Datum::Null),
                        },
                        Err(err) => Step {
                            ops: Vec::new(),
                            then: Then::Faulted(Fault(format!("Serve::next failed: {err:?}"))),
                            spent: Units::default(),
                            reduce: None,
                        },
                    },
                    NativeServePhase::AwaitEffect { caller } => {
                        let mapped = result.map(|r| r.value);
                        let outcome = self.handler.on_effect(mapped);
                        self.apply_outcome(caller, outcome)
                    }
                    NativeServePhase::AwaitReplyAck => self.issue("Serve", "next", Datum::Null),
                }
            }
            Resume::Refused(why) => {
                let phase = std::mem::replace(&mut self.phase, NativeServePhase::AwaitNext);
                match phase {
                    NativeServePhase::AwaitEffect { caller } => {
                        let outcome = self.handler.on_effect(Err(EffectFailure::Edge(EdgeFailure::Refused(format!("{why}")))));
                        self.apply_outcome(caller, outcome)
                    }
                    _ => Step {
                        ops: Vec::new(),
                        then: Then::Faulted(Fault(format!("effect refused: {why}"))),
                        spent: Units::default(),
                        reduce: None,
                    },
                }
            }
            Resume::Interrupted { why } => Step {
                ops: Vec::new(),
                then: Then::Faulted(Fault(format!("interrupted: {why}"))),
                spent: Units::default(),
                reduce: None,
            },
        }
    }
}

/// Construct a [`NativeCogProgram`] from any [`NativeVerbHandler`] factory.
pub fn native_verb_program<H, F>(name: impl Into<String>, factory: F) -> NativeCogProgram
where
    H: NativeVerbHandler,
    F: Fn() -> H + Send + Sync + 'static,
{
    NativeCogProgram::new(name, move |_input, table, next| {
        let mut handles = BTreeMap::new();
        for (handle, install) in table.view() {
            handles.insert(install.name.clone(), handle);
        }
        Box::new(NativeVerbInstance {
            handler: factory(),
            phase: NativeServePhase::AwaitNext,
            handles,
            next_ticket: next,
        })
    })
}

/// Build a [`Grant`] strictly from a manifest [`DeclaredService`] (exact `/service/op` match, no globs).
fn grant_from_declared(cell: &str, declared: &DeclaredService) -> Result<Grant, HostRefusal> {
    let ceiling = match declared.grant.effect_ceiling.as_deref() {
        Some(raw) => EffectCeiling::from_class_str(raw).ok_or_else(|| HostRefusal::InvalidManifest {
            cell: cell.to_string(),
            reason: format!("service `{}` declares unreadable effect_ceiling `{raw}`", declared.id),
        })?,
        None => EffectCeiling::ReadOnly,
    };
    let mut ops = Vec::with_capacity(declared.grant.tools.len());
    for tool in &declared.grant.tools {
        let normalized = tool.strip_prefix('/').unwrap_or(tool);
        if normalized.contains('*') {
            return Err(HostRefusal::InvalidManifest {
                cell: cell.to_string(),
                reason: format!("service `{}` tool grant `{tool}` must be an exact id, not a glob", declared.id),
            });
        }
        let op_id = OperationId::parse(normalized).map_err(|_| HostRefusal::InvalidOperationId {
            operation: tool.clone(),
        })?;
        ops.push(op_id);
    }
    Ok(Grant::of(ops, ceiling))
}

/// Build an [`Install`] for one declared service on an embedded extension cell.
fn install_for_service(
    cell: &str,
    declared: &DeclaredService,
    supplied: &HostSupplied,
) -> Result<(String, Install), HostRefusal> {
    let artifact = format!("{}@{cell}", declared.id);
    let table = HandlerTable::filled(&[supplied]);
    let mut ops: BTreeMap<OpName, Declaration> = BTreeMap::new();

    for op_decl in &declared.operations {
        let op_name = OpName(op_decl.name.clone());
        let raw_class = op_decl.side_effect.as_str();
        let declaration = if !raw_class.is_empty() {
            let side = EffectCeiling::from_class_str(raw_class).ok_or_else(|| HostRefusal::InvalidManifest {
                cell: cell.to_string(),
                reason: format!("operation `{}/{}` declares unreadable side_effect `{raw_class}`", declared.id, op_decl.name),
            })?;
            if side == EffectCeiling::ReadOnly {
                Declaration::read()
            } else {
                Declaration::consequential(side, false).map_err(|err| HostRefusal::InvalidManifest {
                    cell: cell.to_string(),
                    reason: format!("inconsistent declaration on `{}/{}`: {err}", declared.id, op_decl.name),
                })?
            }
        } else {
            Declaration::read()
        };
        ops.insert(op_name, declaration);
    }

    // Also include operations present in the HostSupplied table for this service
    // so attempts reach GatewayEdge and get properly refused by Grant / AuthorityPolicy.
    for (op_id, decl) in table.operations() {
        if op_id.interface() == declared.id {
            ops.entry(OpName(op_id.op().to_string())).or_insert(decl);
        }
    }
    for tool in &declared.grant.tools {
        let normalized = tool.strip_prefix('/').unwrap_or(tool);
        if let Ok(op_id) = OperationId::parse(normalized) {
            if op_id.interface() == declared.id {
                ops.entry(OpName(op_id.op().to_string())).or_insert_with(Declaration::read);
            }
        }
    }

    let install = Install {
        interface: InterfacePin(format!("embedded:{}:{cell}", declared.id)),
        name: declared.id.clone(),
        ops,
        handler: HandlerRef::Edge(Binding {
            artifact: artifact.clone(),
            interface: declared.id.clone(),
            admission: "embedded".to_string(),
        }),
        scopes: ArgumentScopes::default(),
        shapes: BTreeMap::new(),
    };
    Ok((artifact, install))
}

/// Default-deny edge enforcing `Grant` + `HandlerTable` + `AuthorityPolicy` for one `(cell, service)`.
struct GatewayEdge {
    cell: String,
    service: String,
    grant: Grant,
    supplied: Arc<HostSupplied>,
    authority: Arc<dyn AuthorityPolicy>,
    install_principal: Option<String>,
    active_caller: Arc<Mutex<Option<String>>>,
}

impl EdgeHandler for GatewayEdge {
    fn perform(&self, _effect: &EffectName, _attempt: Position, tag: &Tag, arg: &Datum) -> AttemptResult {
        let Ok(op_id) = OperationId::new(&self.service, &tag.op.0) else {
            return AttemptResult::Failed(EdgeFailure::Refused(format!(
                "invalid operation id `{}/{}`",
                self.service, tag.op.0
            )));
        };
        let mut table = HandlerTable::filled(&[self.supplied.as_ref()]);
        let effect = Effect::of(&op_id, arg);
        let admission = match Admission::of(&table, &self.grant, &effect) {
            Ok(admitted) => admitted,
            Err(refusal) => {
                return AttemptResult::Failed(EdgeFailure::Refused(format!("{refusal}")));
            }
        };
        let caller_principal = self
            .active_caller
            .lock()
            .unwrap_or_else(PoisonError::into_inner)
            .clone();
        let ctx = AuthorityContext {
            cell: self.cell.clone(),
            operation: op_id.clone(),
            declaration: admission.declared,
            caller_principal,
            install_principal: self.install_principal.clone(),
        };
        if let Err(denied) = self.authority.check(&ctx) {
            return AttemptResult::Failed(EdgeFailure::Refused(format!("authority_denied: {denied}")));
        }
        match dispatch(&mut table, &self.grant, effect) {
            Ok(done) => AttemptResult::Returned(done.answer.value),
            Err(Failure::Refused(refusal)) => AttemptResult::Failed(EdgeFailure::Refused(format!("{refusal}"))),
            Err(Failure::Edge { failure, .. }) => AttemptResult::Failed(failure),
        }
    }
}

/// Summary metadata of one seated extension cell.
#[derive(Clone, Debug, PartialEq, Eq)]
pub struct SeatedExtensionInfo {
    pub name: String,
    pub sha256: Option<String>,
    pub generation: u64,
    pub services: Vec<String>,
}

struct RegisteredCell {
    never_journaled: NeverJournaled,
    active_caller: Arc<Mutex<Option<String>>>,
    call_lock: Arc<AsyncMutex<()>>,
    sha256: Option<String>,
    generation: u64,
    services: Vec<String>,
}

/// Builder for a standalone, in-process [`EmbeddedHaliwell`] execution host.
pub struct HaliwellBuilder {
    data_dir: Option<PathBuf>,
    identity: EmbeddedIdentityConfig,
    supplied: Arc<HostSupplied>,
    authority: Arc<dyn AuthorityPolicy>,
    #[cfg(feature = "wasm")]
    wasm_limits: WasmLimits,
    #[cfg(feature = "wasm")]
    engine_mode: WasmEngineMode,
    max_journal_bytes: Option<u64>,
    data_dir_budget_bytes: Option<u64>,
}

impl HaliwellBuilder {
    /// Build an embedded host persisted under `data_dir`.
    pub fn new(data_dir: impl Into<PathBuf>) -> Self {
        Self {
            data_dir: Some(data_dir.into()),
            identity: EmbeddedIdentityConfig::InstallKey,
            supplied: Arc::new(HostSupplied::default()),
            authority: Arc::new(AllowAllPolicy),
            #[cfg(feature = "wasm")]
            wasm_limits: WasmLimits::default(),
            #[cfg(feature = "wasm")]
            engine_mode: WasmEngineMode::default_for_host(),
            max_journal_bytes: Some(4 * 1024 * 1024),
            data_dir_budget_bytes: Some(64 * 1024 * 1024),
        }
    }

    /// Build a pure in-memory ephemeral embedded host with zero filesystem I/O.
    pub fn in_memory() -> Self {
        Self {
            data_dir: None,
            identity: EmbeddedIdentityConfig::EphemeralKey,
            supplied: Arc::new(HostSupplied::default()),
            authority: Arc::new(AllowAllPolicy),
            #[cfg(feature = "wasm")]
            wasm_limits: WasmLimits::default(),
            #[cfg(feature = "wasm")]
            engine_mode: WasmEngineMode::default_for_host(),
            max_journal_bytes: None,
            data_dir_budget_bytes: None,
        }
    }

    /// Choose how the embedded host establishes its local identity key.
    pub fn identity(mut self, identity: EmbeddedIdentityConfig) -> Self {
        self.identity = identity;
        self
    }

    /// Set host-wide default/ceiling WebAssembly resource limits.
    #[cfg(feature = "wasm")]
    pub fn wasm_limits(mut self, limits: WasmLimits) -> Self {
        self.wasm_limits = limits;
        self
    }

    /// Select the WebAssembly execution engine (`Cranelift` or `Pulley`).
    #[cfg(feature = "wasm")]
    pub fn engine_mode(mut self, mode: WasmEngineMode) -> Self {
        self.engine_mode = mode;
        self
    }

    /// Configure automatic on-disk journal compaction threshold in bytes (`None` disables).
    pub fn max_journal_bytes(mut self, max_bytes: Option<u64>) -> Self {
        self.max_journal_bytes = max_bytes;
        self
    }

    /// Configure maximum disk budget (bytes) for cached program artifacts under `data_dir`.
    pub fn data_dir_budget_bytes(mut self, budget_bytes: Option<u64>) -> Self {
        self.data_dir_budget_bytes = budget_bytes;
        self
    }

    /// Supply a service value and its operation handlers to the host's capability gateway.
    pub fn supply_handled<T: Any + Send + Sync>(
        self,
        service: &str,
        edge: T,
        entries: Vec<Offered<'static>>,
    ) -> Result<Self, HostRefusal> {
        self.supplied.supply_handled(service, edge, entries)?;
        Ok(self)
    }

    /// Supply a service value with no operation handlers.
    pub fn supply<T: Any + Send + Sync>(self, service: &str, edge: T) -> Result<Self, HostRefusal> {
        self.supplied.supply(service, edge)?;
        Ok(self)
    }

    /// Install a pluggable [`AuthorityPolicy`] checked before every host capability executes.
    pub fn authority_policy(mut self, policy: Arc<dyn AuthorityPolicy>) -> Self {
        self.authority = policy;
        self
    }

    /// Start the embedded [`CellHost`] and initialize local key custody.
    pub async fn build(self) -> Result<EmbeddedHaliwell, HostRefusal> {
        let is_in_memory = self.data_dir.is_none();
        let root = match self.data_dir {
            Some(dir) => {
                std::fs::create_dir_all(&dir)?;
                dir
            }
            None => PathBuf::new(),
        };

        let effective_identity = if is_in_memory && self.identity == EmbeddedIdentityConfig::InstallKey {
            EmbeddedIdentityConfig::EphemeralKey
        } else {
            self.identity
        };

        let (install_principal, digest_keys) = match effective_identity {
            EmbeddedIdentityConfig::None => (None, None),
            EmbeddedIdentityConfig::InstallKey => {
                let signing_key = load_or_mint_install_key(&root)?;
                let pub_hex = hex::encode(signing_key.verifying_key().to_bytes());
                let mut raw_secret = signing_key.to_bytes();
                let mut derived = never_journaled_key(&raw_secret);
                raw_secret.zeroize();
                checked_under(&root, &derived)?;
                let keys = DigestKeys::handed(&derived);
                derived.zeroize();
                (Some(format!("install:{pub_hex}")), Some(Arc::new(keys)))
            }
            EmbeddedIdentityConfig::EphemeralKey => {
                let mut raw_secret = [0u8; 32];
                rand::RngCore::fill_bytes(&mut rand::rng(), &mut raw_secret);
                let signing_key = SigningKey::from_bytes(&raw_secret);
                let pub_hex = hex::encode(signing_key.verifying_key().to_bytes());
                let mut derived = never_journaled_key(&raw_secret);
                raw_secret.zeroize();
                let keys = DigestKeys::handed(&derived);
                derived.zeroize();
                (Some(format!("ephemeral:{pub_hex}")), Some(Arc::new(keys)))
            }
        };

        let has_key = digest_keys.is_some();
        let cell_host = if is_in_memory {
            CellHost::start_in_memory(BTreeMap::new(), None)
                .await?
                .with_never_journaled_key(Arc::new(move || has_key))
        } else {
            let host_dir = root.join("cell-host");
            let host = CellHost::start(&host_dir, BTreeMap::new())
                .await?
                .with_never_journaled_key(Arc::new(move || has_key));
            if let Some(limit) = self.max_journal_bytes {
                host.set_auto_compact_bytes(Some(limit))?;
            }
            host
        };

        Ok(EmbeddedHaliwell {
            root,
            cell_host,
            supplied: self.supplied,
            authority: self.authority,
            install_principal,
            digest_keys,
            #[cfg(feature = "wasm")]
            wasm_limits: self.wasm_limits,
            #[cfg(feature = "wasm")]
            engine_mode: self.engine_mode,
            data_dir_budget_bytes: self.data_dir_budget_bytes,
            cells: Mutex::new(BTreeMap::new()),
        })
    }
}

/// Standalone, in-process MIT Haliwell execution host for foreign applications.
pub struct EmbeddedHaliwell {
    root: PathBuf,
    cell_host: CellHost,
    supplied: Arc<HostSupplied>,
    authority: Arc<dyn AuthorityPolicy>,
    install_principal: Option<String>,
    digest_keys: Option<Arc<DigestKeys>>,
    #[cfg(feature = "wasm")]
    wasm_limits: WasmLimits,
    #[cfg(feature = "wasm")]
    engine_mode: WasmEngineMode,
    data_dir_budget_bytes: Option<u64>,
    cells: Mutex<BTreeMap<String, Arc<RegisteredCell>>>,
}

impl EmbeddedHaliwell {
    /// Root directory holding this embedded host's local journal and key material.
    pub fn data_dir(&self) -> &Path {
        &self.root
    }

    /// Invisible local install principal (`install:<hex>` or `ephemeral:<hex>`), when keyed.
    pub fn install_principal(&self) -> Option<&str> {
        self.install_principal.as_deref()
    }

    /// The host-supplied service table backing this instance.
    pub fn host_supplied(&self) -> &HostSupplied {
        &self.supplied
    }

    fn prepare_cell(&self, spec: &ExtensionSpec) -> Result<(Vec<Install>, Arc<RegisteredCell>), HostRefusal> {
        if spec.never_journaled.any() && self.digest_keys.is_none() {
            return Err(HostRefusal::NeverJournaledUnkeyed { cell: spec.name.clone() });
        }
        let active_caller: Arc<Mutex<Option<String>>> = Arc::new(Mutex::new(None));
        let mut installs = Vec::with_capacity(spec.services.len());
        let mut mounted_names = BTreeSet::new();
        for declared in &spec.services {
            if !mounted_names.insert(declared.id.clone()) {
                return Err(HostRefusal::InvalidManifest {
                    cell: spec.name.clone(),
                    reason: format!("duplicate declared service `{}`", declared.id),
                });
            }
            let grant = grant_from_declared(&spec.name, declared)?;
            let (artifact, install) = install_for_service(&spec.name, declared, &self.supplied)?;
            let edge = Arc::new(GatewayEdge {
                cell: spec.name.clone(),
                service: declared.id.clone(),
                grant,
                supplied: Arc::clone(&self.supplied),
                authority: Arc::clone(&self.authority),
                install_principal: self.install_principal.clone(),
                active_caller: Arc::clone(&active_caller),
            });
            self.cell_host.mount(&artifact, edge)?;
            installs.push(install);
        }
        let prev_gen = self
            .cells
            .lock()
            .unwrap_or_else(PoisonError::into_inner)
            .get(&spec.name)
            .map_or(0, |r| r.generation);
        let services: Vec<String> = spec.services.iter().map(|s| s.id.clone()).collect();
        let record = Arc::new(RegisteredCell {
            never_journaled: spec.never_journaled.clone(),
            active_caller,
            call_lock: Arc::new(AsyncMutex::new(())),
            sha256: None,
            generation: prev_gen + 1,
            services,
        });
        Ok((installs, record))
    }

    /// Seat a compiled-in native extension under `spec` and `version_tag`.
    pub async fn register_native(
        &self,
        spec: ExtensionSpec,
        version_tag: &str,
        program: NativeCogProgram,
    ) -> Result<CogId, HostRefusal> {
        let (installs, record) = self.prepare_cell(&spec)?;
        let cog = self
            .cell_host
            .seat_native_cog(&spec.name, version_tag, program, &spec.never_journaled, installs)
            .await
            .map_err(|e| map_seat_error(&spec.name, e))?;
        self.cells
            .lock()
            .unwrap_or_else(PoisonError::into_inner)
            .insert(spec.name, record);
        Ok(cog)
    }

    /// Host-wide default/ceiling WebAssembly resource limits.
    #[cfg(feature = "wasm")]
    pub fn wasm_limits(&self) -> WasmLimits {
        self.wasm_limits
    }

    /// Selected WebAssembly execution engine (`Cranelift` or `Pulley`).
    #[cfg(feature = "wasm")]
    pub fn engine_mode(&self) -> WasmEngineMode {
        self.engine_mode
    }

    /// Report current journal and checkpoint storage footprint.
    pub async fn journal_stats(&self) -> Result<ShellJournalStats, HostRefusal> {
        Ok(self.cell_host.journal_stats().await?)
    }

    /// Run a checkpoint-anchored compaction pass (and prune superseded program artifacts if budgeted).
    pub async fn compact(&self) -> Result<CompactionStats, HostRefusal> {
        let stats = self.cell_host.compact().await?;
        self.enforce_program_dir_budget();
        Ok(stats)
    }

    /// List all currently seated extensions with their content SHA-256, generation, and services.
    pub fn list_extensions(&self) -> Vec<SeatedExtensionInfo> {
        self.cells
            .lock()
            .unwrap_or_else(PoisonError::into_inner)
            .iter()
            .map(|(name, rec)| SeatedExtensionInfo {
                name: name.clone(),
                sha256: rec.sha256.clone(),
                generation: rec.generation,
                services: rec.services.clone(),
            })
            .collect()
    }

    fn enforce_program_dir_budget(&self) {
        let Some(budget) = self.data_dir_budget_bytes else { return };
        if self.cell_host.is_in_memory() {
            return;
        }
        let programs_dir = self.cell_host.dir().join("programs");
        let Ok(entries) = std::fs::read_dir(&programs_dir) else { return };
        let mut files: Vec<(std::time::SystemTime, u64, PathBuf)> = entries
            .flatten()
            .filter_map(|e| {
                let meta = e.metadata().ok()?;
                if !meta.is_file() {
                    return None;
                }
                let modified = meta.modified().unwrap_or(std::time::UNIX_EPOCH);
                Some((modified, meta.len(), e.path()))
            })
            .collect();
        let mut total: u64 = files.iter().map(|(_, len, _)| *len).sum();
        if total <= budget {
            return;
        }
        files.sort_by_key(|(modified, _, _)| *modified);
        let target = budget.saturating_mul(7) / 8;
        for (_, len, path) in files {
            if total <= target {
                break;
            }
            if std::fs::remove_file(&path).is_ok() {
                total = total.saturating_sub(len);
            }
        }
    }

    /// Seat a sandboxed WebAssembly extension module under `spec`.
    #[cfg(feature = "wasm")]
    pub async fn load_wasm(
        &self,
        spec: ExtensionSpec,
        wasm_bytes: &[u8],
        expected_sha256: Option<&str>,
        metering: CogMetering,
    ) -> Result<CogId, HostRefusal> {
        self.load_wasm_with_limits(spec, wasm_bytes, expected_sha256, metering, None)
            .await
    }

    /// Seat a sandboxed WebAssembly extension module with optional per-extension
    /// [`WasmLimits`] clamped to this host's ceiling.
    #[cfg(feature = "wasm")]
    pub async fn load_wasm_with_limits(
        &self,
        spec: ExtensionSpec,
        wasm_bytes: &[u8],
        expected_sha256: Option<&str>,
        metering: CogMetering,
        limits: Option<WasmLimits>,
    ) -> Result<CogId, HostRefusal> {
        use sha2::{Digest, Sha256};
        let (installs, mut record_inner) = self.prepare_cell(&spec)?;
        let effective_limits = match limits {
            Some(l) => l.clamped_to(self.wasm_limits),
            None => self.wasm_limits,
        };
        let runtime_metering = match metering {
            CogMetering::Fuel => Metering::Fuel,
            CogMetering::Epoch => Metering::Epoch,
        };
        let actual_sha256 = hex::encode(Sha256::digest(wasm_bytes));
        let cog = self
            .cell_host
            .seat_wasm_with_config(
                &spec.name,
                wasm_bytes,
                expected_sha256,
                runtime_metering,
                self.engine_mode,
                effective_limits,
                &spec.never_journaled,
                installs,
            )
            .await
            .map_err(|e| map_seat_error(&spec.name, e))?;
        if let Some(rec) = Arc::get_mut(&mut record_inner) {
            rec.sha256 = Some(actual_sha256);
        }
        self.cells
            .lock()
            .unwrap_or_else(PoisonError::into_inner)
            .insert(spec.name, record_inner);
        self.enforce_program_dir_budget();
        Ok(cog)
    }

    /// Hot-swap an already-seated WebAssembly extension to a new module version cleanly.
    #[cfg(feature = "wasm")]
    pub async fn hot_swap_wasm(
        &self,
        spec: ExtensionSpec,
        new_wasm_bytes: &[u8],
        expected_sha256: Option<&str>,
        metering: CogMetering,
    ) -> Result<CogId, HostRefusal> {
        self.load_wasm_with_limits(spec, new_wasm_bytes, expected_sha256, metering, None)
            .await
    }

    /// Hot-swap an already-seated WebAssembly extension with optional per-extension [`WasmLimits`].
    #[cfg(feature = "wasm")]
    pub async fn hot_swap_wasm_with_limits(
        &self,
        spec: ExtensionSpec,
        new_wasm_bytes: &[u8],
        expected_sha256: Option<&str>,
        metering: CogMetering,
        limits: Option<WasmLimits>,
    ) -> Result<CogId, HostRefusal> {
        self.load_wasm_with_limits(spec, new_wasm_bytes, expected_sha256, metering, limits)
            .await
    }

    /// Unseat and stop a seated extension cell cleanly.
    pub async fn unload(&self, cell: &str) -> Result<bool, HostRefusal> {
        let removed = self.cell_host.unseat(cell).await?;
        self.cells
            .lock()
            .unwrap_or_else(PoisonError::into_inner)
            .remove(cell);
        Ok(removed)
    }

    /// Invoke one verb on a seated extension cell.
    pub async fn ask(&self, ask: VerbAsk) -> Result<Datum, HostRefusal> {
        let record = self
            .cells
            .lock()
            .unwrap_or_else(PoisonError::into_inner)
            .get(&ask.cell)
            .cloned()
            .ok_or_else(|| HostRefusal::NotSeated { cell: ask.cell.clone() })?;

        let redacted_body = self.redact_never_journaled(&ask, &record.never_journaled)?;

        // Serialize caller principal attribution per cell across the turn so GatewayEdge sees the exact caller.
        let _guard = record.call_lock.lock().await;
        {
            let mut slot = record.active_caller.lock().unwrap_or_else(PoisonError::into_inner);
            *slot = ask.caller_principal.clone();
        }
        let outcome = self
            .cell_host
            .input(
                &ask.cell,
                &ask.call_id,
                &ask.entry,
                redacted_body,
                InputClass::Write,
                ask.timeout,
            )
            .await;
        {
            let mut slot = record.active_caller.lock().unwrap_or_else(PoisonError::into_inner);
            *slot = None;
        }
        outcome.map_err(|err| match err {
            CellHostRefused::NotSeated(cell) => HostRefusal::NotSeated { cell },
            CellHostRefused::TimedOut { cell, after } => HostRefusal::TimedOut { cell, after },
            other => HostRefusal::CellHost(other),
        })
    }

    fn redact_never_journaled(&self, ask: &VerbAsk, declared: &NeverJournaled) -> Result<Datum, HostRefusal> {
        let Some(secret_fields) = declared.entering(&ask.entry) else {
            return Ok(ask.body.clone());
        };
        if secret_fields.is_empty() {
            return Ok(ask.body.clone());
        }
        let Some(keys) = self.digest_keys.as_ref() else {
            return Err(HostRefusal::NeverJournaledUnkeyed { cell: ask.cell.clone() });
        };
        let Datum::Map(mut map) = ask.body.clone() else {
            return Ok(ask.body.clone());
        };
        for field in secret_fields {
            if let Some(secret_val) = map.get(field) {
                let canonical = secret_val.to_cbor();
                let digest = format!("b3k:{}", blake3::keyed_hash(keys.fields(), &canonical).to_hex());
                let mut inner = BTreeMap::new();
                inner.insert("call".to_string(), Datum::Text(ask.call_id.clone()));
                inner.insert("field".to_string(), Datum::Text(field.clone()));
                inner.insert("digest".to_string(), Datum::Text(digest));
                let mut wrapper = BTreeMap::new();
                wrapper.insert(NEVER_JOURNALED.to_string(), Datum::Map(inner));
                map.insert(field.clone(), Datum::Map(wrapper));
            }
        }
        Ok(Datum::Map(map))
    }

    /// Stop the embedded host cleanly, draining its shell and releasing its journal lock.
    pub async fn shutdown(self) {
        self.cell_host.stop().await;
    }
}

fn map_seat_error(cell: &str, err: CellHostRefused) -> HostRefusal {
    match err {
        CellHostRefused::HashMismatch { cell, expected, actual } => {
            HostRefusal::HashMismatch { cell, expected, actual }
        }
        CellHostRefused::Wasm { cell, why } => HostRefusal::WasmRefused { cell, reason: why },
        CellHostRefused::NotIncarnated { cell } => HostRefusal::NeverJournaledUnkeyed { cell },
        other => {
            let _ = cell;
            HostRefusal::CellHost(other)
        }
    }
}
```

## Conformance, security, and dual-runtime proof suite

Every invariant of `architecture:haliwell-public-surface` is tested standalone
with zero `x0kd` and zero `x0k-operations`: default-deny `HostSupplied`
gateway, pluggable `AuthorityPolicy`, WASM fuel/epoch/memory/import/size/SHA-256
confinement, `NeverJournaled` journal hygiene, hot-swap/restart/multi-instance
isolation, and `NativeVerbHandler` vs real Rust-compiled `wasm32-unknown-unknown`
extension parity.

<a name="chunk-embedded-host-tests"></a><sub>[`tests/embedded/embedded_host.rs`](../../crates/x0k-cell-hosting/tests/embedded/embedded_host.rs) · `#embedded-host-tests`</sub>

```rust {#embedded-host-tests file="tests/embedded/embedded_host.rs"}
//! Standalone conformance & security suite for `x0k-cell-hosting::embedded`
//! (`corpora/x0k/implementation/platform/cell-hosting-embedded.md`).

use std::collections::BTreeMap;
use std::path::PathBuf;
use std::sync::atomic::{AtomicUsize, Ordering};
use std::sync::{Arc, Mutex};
use std::time::{Duration, Instant};

use sha2::{Digest, Sha256};
use x0k_cell_hosting::embedded::{
    native_verb_program, AuthorityContext, AuthorityDenied, AuthorityPolicy,
    EmbeddedIdentityConfig, ExtensionSpec, HaliwellBuilder, HostRefusal, NativeVerbHandler,
    NativeVerbOutcome, VerbAsk,
};
use x0k_cell_hosting::handler_table::{Handler, Offered, Supplied};
use x0k_cell_manifest::{CogMetering, DeclaredOperation, DeclaredService, NeverJournaled, ServiceGrant};
use x0k_runtime_contract::{
    Binding, Datum, Declaration, Dispatcher, Effect, EffectCeiling, EffectResult, Failure, OperationId,
};

struct CountingDispatcher {
    decl: Declaration,
    calls: Arc<AtomicUsize>,
    prefix: &'static str,
}

impl Dispatcher for CountingDispatcher {
    fn declaration_of(&self, _: &OperationId) -> Option<Declaration> {
        Some(self.decl)
    }
    fn binding_of(&self, _: &OperationId) -> Option<Binding> {
        None
    }
    fn handle(&mut self, effect: Effect<'_>, _: Option<&Binding>) -> Result<EffectResult, Failure> {
        self.calls.fetch_add(1, Ordering::SeqCst);
        let text = match effect.argument {
            Datum::Text(s) => format!("{}:{s}", self.prefix),
            other => format!("{}:{other:?}", self.prefix),
        };
        Ok(EffectResult::of(Datum::Text(text)))
    }
}

fn offered(op: &str, decl: Declaration, calls: Arc<AtomicUsize>, prefix: &'static str) -> Offered<'static> {
    Supplied {
        operation: OperationId::parse(op).expect("valid op id"),
        declaration: decl,
        binding: None,
        handler: Arc::new(Mutex::new(CountingDispatcher { decl, calls, prefix })) as Handler<'static>,
    }
}

struct MaintainerOnlyAdmin;

impl AuthorityPolicy for MaintainerOnlyAdmin {
    fn check(&self, ctx: &AuthorityContext) -> Result<(), AuthorityDenied> {
        if ctx.operation.interface() == "admin" && ctx.caller_principal.as_deref() != Some("signer:maintainer") {
            return Err(AuthorityDenied {
                cell: ctx.cell.clone(),
                operation: ctx.operation.to_string(),
                reason: "requires signer:maintainer principal".into(),
            });
        }
        Ok(())
    }
}

#[derive(Default)]
struct NativeEcho;

impl NativeVerbHandler for NativeEcho {
    fn on_verb(&mut self, entry: &str, body: Datum) -> NativeVerbOutcome {
        match entry {
            "ping" => {
                let mut out = BTreeMap::new();
                out.insert("version".into(), Datum::Text("v1".into()));
                out.insert("echo".into(), body);
                NativeVerbOutcome::Reply(Datum::Map(out))
            }
            "read_kv" => NativeVerbOutcome::Call { interface: "kv".into(), op: "get".into(), arg: body },
            "write_kv" => NativeVerbOutcome::Call { interface: "kv".into(), op: "set".into(), arg: body },
            "call_privileged" => NativeVerbOutcome::Call { interface: "admin".into(), op: "deploy".into(), arg: body },
            other => NativeVerbOutcome::Error(format!("unknown verb `{other}`")),
        }
    }
}

fn declared_service(id: &str, tools: &[&str], ceiling: Option<&str>, ops: &[(&str, &str)]) -> DeclaredService {
    DeclaredService {
        id: id.into(),
        grant: ServiceGrant {
            tools: tools.iter().map(|s| (*s).to_string()).collect(),
            effect_ceiling: ceiling.map(str::to_string),
            limits: x0k_runtime_contract::OperationLimits::default(),
            reads: Vec::new(),
            walks: Vec::new(),
            walker: None,
        },
        operations: ops
            .iter()
            .map(|(op, se)| DeclaredOperation {
                name: (*op).to_string(),
                side_effect: (*se).to_string(),
            })
            .collect(),
    }
}

fn load_compiled_wasm_example(name: &str) -> Vec<u8> {
    if let Some(dir) = std::env::var_os("X0K_WASM_EXAMPLES_DIR") {
        let p = PathBuf::from(dir).join(format!("{name}.wasm"));
        if p.exists() {
            return std::fs::read(&p).expect("read wasm from X0K_WASM_EXAMPLES_DIR");
        }
    }
    if let Ok(exe) = std::env::current_exe() {
        for ancestor in exe.ancestors() {
            for profile in ["release", "debug"] {
                let candidate = ancestor
                    .join("wasm32-unknown-unknown")
                    .join(profile)
                    .join("examples")
                    .join(format!("{name}.wasm"));
                if candidate.exists() {
                    return std::fs::read(&candidate).expect("read compiled wasm example");
                }
            }
        }
    }
    // Fallback for standalone projected repositories: build the wasm32 examples once into target/.
    let status = std::process::Command::new("cargo")
        .args([
            "build",
            "--quiet",
            "-p",
            "x0k-wasm-guest",
            "--examples",
            "--target",
            "wasm32-unknown-unknown",
            "--release",
        ])
        .status()
        .expect("invoke cargo to build wasm32 examples");
    assert!(status.success(), "cargo build wasm32 examples failed");
    if let Ok(exe) = std::env::current_exe() {
        for ancestor in exe.ancestors() {
            let candidate = ancestor
                .join("wasm32-unknown-unknown")
                .join("release")
                .join("examples")
                .join(format!("{name}.wasm"));
            if candidate.exists() {
                return std::fs::read(&candidate).expect("read newly compiled wasm example");
            }
        }
    }
    let fallback = PathBuf::from("target/wasm32-unknown-unknown/release/examples").join(format!("{name}.wasm"));
    std::fs::read(&fallback).expect("read compiled wasm example from target/")
}

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn default_deny_gateway_authority_policy_and_dual_runtime_parity() {
    let kv_reads = Arc::new(AtomicUsize::new(0));
    let kv_writes = Arc::new(AtomicUsize::new(0));
    let secret_calls = Arc::new(AtomicUsize::new(0));
    let admin_calls = Arc::new(AtomicUsize::new(0));

    let write_decl = Declaration::consequential(EffectCeiling::IdempotentWrite, false).expect("valid decl");
    let host = HaliwellBuilder::in_memory()
        .supply_handled(
            "kv",
            Arc::new(()),
            vec![
                offered("kv/get", Declaration::read(), Arc::clone(&kv_reads), "kv-read"),
                offered("kv/set", write_decl, Arc::clone(&kv_writes), "kv-write"),
            ],
        )
        .expect("supply kv")
        .supply_handled(
            "secret",
            Arc::new(()),
            vec![offered("secret/leak", Declaration::read(), Arc::clone(&secret_calls), "leaked")],
        )
        .expect("supply secret")
        .supply_handled(
            "admin",
            Arc::new(()),
            vec![offered("admin/deploy", write_decl, Arc::clone(&admin_calls), "deployed")],
        )
        .expect("supply admin")
        .authority_policy(Arc::new(MaintainerOnlyAdmin))
        .build()
        .await
        .expect("build embedded host");

    let spec = |name: &str| {
        ExtensionSpec::new(name).with_services(vec![
            declared_service(
                "kv",
                &["/kv/get", "/kv/set"],
                Some("read_only"),
                &[("get", "read_only"), ("set", "idempotent_write")],
            ),
            declared_service(
                "admin",
                &["/admin/deploy"],
                Some("idempotent_write"),
                &[("deploy", "idempotent_write")],
            ),
        ])
    };

    // Seat BOTH a compiled-in native extension AND the real Rust-compiled wasm32 guest!
    host.register_native(spec("native_ext"), "1", native_verb_program("native_echo", NativeEcho::default))
        .await
        .expect("register native");

    let wasm_v1 = load_compiled_wasm_example("echo_extension");
    let sha = hex::encode(Sha256::digest(&wasm_v1));
    host.load_wasm(spec("wasm_ext"), &wasm_v1, Some(&sha), CogMetering::Fuel)
        .await
        .expect("load wasm");

    for (idx, cell) in ["native_ext", "wasm_ext"].into_iter().enumerate() {
        // 1. Ping succeeds identically on both runtimes
        let ping = host
            .ask(VerbAsk::new(cell, format!("ping-{idx}"), "ping", Datum::Text("hi".into())))
            .await
            .expect("ping");
        if let Datum::Map(m) = ping {
            assert_eq!(m.get("version"), Some(&Datum::Text("v1".into())));
            assert_eq!(m.get("echo"), Some(&Datum::Text("hi".into())));
        } else {
            panic!("expected map from ping on {cell}, got {ping:?}");
        }

        // 2. Declared ReadOnly op succeeds through HostSupplied
        let before_reads = kv_reads.load(Ordering::SeqCst);
        let read_ans = host
            .ask(VerbAsk::new(cell, format!("read-{idx}"), "read_kv", Datum::Text("k1".into())))
            .await
            .expect("read_kv");
        assert_eq!(read_ans, Datum::Text("kv-read:k1".into()));
        assert_eq!(kv_reads.load(Ordering::SeqCst), before_reads + 1);

        // 3. Declared op exceeding ReadOnly ceiling is refused BEFORE handler runs
        let before_writes = kv_writes.load(Ordering::SeqCst);
        let write_ans = host
            .ask(VerbAsk::new(cell, format!("write-{idx}"), "write_kv", Datum::Text("k1".into())))
            .await
            .expect("write_kv returns error reply");
        assert!(format!("{write_ans:?}").contains("error"), "expected ceiling refusal on {cell}: {write_ans:?}");
        assert_eq!(kv_writes.load(Ordering::SeqCst), before_writes, "handler must never run past ceiling");

        // 4. AuthorityPolicy denies unprivileged caller BEFORE admin handler runs
        let before_admin = admin_calls.load(Ordering::SeqCst);
        let denied = host
            .ask(
                VerbAsk::new(cell, format!("adm-deny-{idx}"), "call_privileged", Datum::Text("v1".into()))
                    .with_caller_principal("signer:guest"),
            )
            .await
            .expect("returns refused reply");
        assert!(format!("{denied:?}").contains("authority_denied"), "expected authority_denied on {cell}: {denied:?}");
        assert_eq!(admin_calls.load(Ordering::SeqCst), before_admin, "admin handler must never run when denied");

        // 5. AuthorityPolicy permits maintainer caller
        let ok = host
            .ask(
                VerbAsk::new(cell, format!("adm-ok-{idx}"), "call_privileged", Datum::Text("v1".into()))
                    .with_caller_principal("signer:maintainer"),
            )
            .await
            .expect("admin allowed");
        assert_eq!(ok, Datum::Text("deployed:v1".into()));
        assert_eq!(admin_calls.load(Ordering::SeqCst), before_admin + 1);
    }

    // 6. Warm dispatch latency check on compiled WASM guest (while healthy)
    let t0 = Instant::now();
    for i in 0u64..10 {
        let _ = host
            .ask(VerbAsk::new("wasm_ext", format!("bench-{i}"), "ping", Datum::Integer(i.into())))
            .await
            .expect("warm ping");
    }
    let avg_ms = t0.elapsed().as_secs_f64() * 1000.0 / 10.0;
    assert!(avg_ms < 500.0, "unexpectedly slow warm dispatch: {avg_ms:.2}ms");

    // 7. Undeclared service on WASM guest faults/refuses the guest without ever touching secret handler
    let undeclared = host
        .ask(VerbAsk::new("wasm_ext", "un-1", "call_undeclared", Datum::Null).with_timeout(Duration::from_secs(5)))
        .await;
    assert!(undeclared.is_err(), "undeclared service must fault or be refused, got {undeclared:?}");
    assert_eq!(secret_calls.load(Ordering::SeqCst), 0, "undeclared service handler must never run");

    host.shutdown().await;
}

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn wasm_sandbox_confinement_hash_imports_size_fuel_epoch_and_oom() {
    let host = HaliwellBuilder::in_memory().build().await.expect("build host");
    let wasm_v1 = load_compiled_wasm_example("echo_extension");

    // 1. SHA-256 mismatch refused before admission
    let bad_hash = "0000000000000000000000000000000000000000000000000000000000000000";
    let err = host
        .load_wasm(ExtensionSpec::new("bad_sha"), &wasm_v1, Some(bad_hash), CogMetering::Fuel)
        .await
        .expect_err("hash mismatch must fail");
    assert!(matches!(err, HostRefusal::HashMismatch { .. }), "got {err:?}");

    // 2. Oversized module (>8 MiB) refused
    let oversized = vec![0u8; 9 * 1024 * 1024];
    let err = host
        .load_wasm(ExtensionSpec::new("too_big"), &oversized, None, CogMetering::Fuel)
        .await
        .expect_err("oversized must fail");
    assert!(matches!(err, HostRefusal::WasmRefused { .. }), "got {err:?}");

    // 3. Module importing WASI (wasi_snapshot_preview1::fd_write) rejected at admission
    // Minimal valid wasm binary declaring import wasi_snapshot_preview1.fd_write () -> ()
    let wasi_import_wasm: &[u8] = &[
        0x00, 0x61, 0x73, 0x6d, 0x01, 0x00, 0x00, 0x00, // magic + version
        0x01, 0x04, 0x01, 0x60, 0x00, 0x00, // type section: () -> ()
        0x02, 0x23, 0x01, // import section: 1 import
        0x16, b'w', b'a', b's', b'i', b'_', b's', b'n', b'a', b'p', b's', b'h', b'o', b't', b'_',
        b'p', b'r', b'e', b'v', b'i', b'e', b'w', b'1',
        0x08, b'f', b'd', b'_', b'w', b'r', b'i', b't', b'e',
        0x00, 0x00, // func type 0
    ];
    let err = host
        .load_wasm(ExtensionSpec::new("wasi_guest"), wasi_import_wasm, None, CogMetering::Fuel)
        .await
        .expect_err("WASI import must be refused");
    assert!(
        matches!(&err, HostRefusal::WasmRefused { reason, .. } if reason.contains("import-free")),
        "expected import-free refusal, got {err:?}"
    );

    // 4. Infinite loop trapped by Fuel metering without crashing host
    host.load_wasm(ExtensionSpec::new("spin_fuel"), &wasm_v1, None, CogMetering::Fuel)
        .await
        .expect("seat spin_fuel");
    let spin_res = host
        .ask(VerbAsk::new("spin_fuel", "s1", "spin", Datum::Null).with_timeout(Duration::from_secs(10)))
        .await;
    assert!(spin_res.is_err(), "infinite loop must trap under fuel metering");

    // 5. Infinite loop trapped by Epoch metering without crashing host
    host.load_wasm(ExtensionSpec::new("spin_epoch"), &wasm_v1, None, CogMetering::Epoch)
        .await
        .expect("seat spin_epoch");
    let spin_epoch_res = host
        .ask(VerbAsk::new("spin_epoch", "s2", "spin", Datum::Null).with_timeout(Duration::from_secs(10)))
        .await;
    assert!(spin_epoch_res.is_err(), "infinite loop must trap under epoch metering");

    // 6. 128 MiB OOM bomb trapped by 64 MiB StoreLimits without crashing host
    host.load_wasm(ExtensionSpec::new("oom_guest"), &wasm_v1, None, CogMetering::Fuel)
        .await
        .expect("seat oom_guest");
    let oom_res = host
        .ask(VerbAsk::new("oom_guest", "o1", "oom", Datum::Null).with_timeout(Duration::from_secs(10)))
        .await;
    assert!(oom_res.is_err(), "128 MiB allocation must trap under 64 MiB memory limit");

    // Host remains completely healthy after all traps!
    host.load_wasm(ExtensionSpec::new("survivor"), &wasm_v1, None, CogMetering::Fuel)
        .await
        .expect("seat survivor");
    let ok = host
        .ask(VerbAsk::new("survivor", "ok1", "ping", Datum::Text("alive".into())))
        .await
        .expect("host healthy after traps");
    assert!(format!("{ok:?}").contains("alive"));

    host.shutdown().await;
}

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn never_journaled_secret_hygiene_and_unkeyed_refusal() {
    let wasm_v1 = load_compiled_wasm_example("echo_extension");
    let mut nj_map = BTreeMap::new();
    nj_map.insert("ping".to_string(), vec!["api_token".to_string()]);
    let nj = NeverJournaled::for_entries(nj_map);

    // 1. Unkeyed host refuses cell declaring never_journaled inputs
    let unkeyed = HaliwellBuilder::in_memory()
        .identity(EmbeddedIdentityConfig::None)
        .build()
        .await
        .expect("build unkeyed");
    let refused = unkeyed
        .load_wasm(ExtensionSpec::new("secret_cell").with_never_journaled(nj.clone()), &wasm_v1, None, CogMetering::Fuel)
        .await
        .expect_err("unkeyed host must refuse never_journaled cell");
    assert!(matches!(refused, HostRefusal::NeverJournaledUnkeyed { .. }), "got {refused:?}");
    unkeyed.shutdown().await;

    // 2. Keyed host redacts secret field before journaling so plaintext never touches journal.x0kj
    let dir = tempfile::tempdir().expect("tempdir");
    let keyed = HaliwellBuilder::new(dir.path())
        .identity(EmbeddedIdentityConfig::InstallKey)
        .build()
        .await
        .expect("build keyed");
    assert!(keyed.install_principal().is_some());
    keyed
        .load_wasm(ExtensionSpec::new("secret_cell").with_never_journaled(nj), &wasm_v1, None, CogMetering::Fuel)
        .await
        .expect("seat secret_cell");

    let secret = "super-secret-bearer-token-99887766";
    let body = Datum::Map(BTreeMap::from([
        ("api_token".into(), Datum::Text(secret.into())),
        ("public".into(), Datum::Text("visible".into())),
    ]));
    let reply = keyed
        .ask(VerbAsk::new("secret_cell", "nj-1", "ping", body))
        .await
        .expect("call succeeds");
    // The cog received the digest placeholder instead of the raw secret!
    let reply_dbg = format!("{reply:?}");
    assert!(!reply_dbg.contains(secret), "plaintext secret must not leak into cog reply");
    assert!(reply_dbg.contains("never_journaled"), "expected never_journaled placeholder");

    let journal_bytes = std::fs::read(dir.path().join("cell-host").join("journal.x0kj")).expect("read journal");
    assert!(
        !journal_bytes.windows(secret.len()).any(|w| w == secret.as_bytes()),
        "plaintext secret must never appear in journal.x0kj"
    );
    keyed.shutdown().await;
}

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn hot_swap_unload_restart_identity_and_multi_instance_isolation() {
    let wasm_v1 = load_compiled_wasm_example("echo_extension");
    let wasm_v2 = load_compiled_wasm_example("v2_extension");
    let dir = tempfile::tempdir().expect("tempdir");

    let host = HaliwellBuilder::new(dir.path())
        .identity(EmbeddedIdentityConfig::InstallKey)
        .build()
        .await
        .expect("build host");
    let first_principal = host.install_principal().expect("principal").to_string();

    // Load v1 -> ping returns v1
    host.load_wasm(ExtensionSpec::new("ext"), &wasm_v1, None, CogMetering::Fuel)
        .await
        .expect("load v1");
    let r1 = host.ask(VerbAsk::new("ext", "c1", "ping", Datum::Text("x".into()))).await.expect("v1");
    assert!(format!("{r1:?}").contains("v1"));

    // Hot-swap to v2 -> ping returns v2
    host.hot_swap_wasm(ExtensionSpec::new("ext"), &wasm_v2, None, CogMetering::Fuel)
        .await
        .expect("hot-swap v2");
    let r2 = host.ask(VerbAsk::new("ext", "c2", "ping", Datum::Text("x".into()))).await.expect("v2");
    assert!(format!("{r2:?}").contains("v2"));

    // Unload -> further asks return NotSeated
    assert!(host.unload("ext").await.expect("unload"));
    let gone = host.ask(VerbAsk::new("ext", "c3", "ping", Datum::Null)).await.expect_err("unloaded");
    assert!(matches!(gone, HostRefusal::NotSeated { .. }));
    host.shutdown().await;

    // Restart over same data_dir -> identical persistent install_principal
    let restarted = HaliwellBuilder::new(dir.path())
        .identity(EmbeddedIdentityConfig::InstallKey)
        .build()
        .await
        .expect("restart host");
    assert_eq!(restarted.install_principal(), Some(first_principal.as_str()));

    // Second independent instance in the same process stays completely isolated
    let calls_a = Arc::new(AtomicUsize::new(0));
    let calls_b = Arc::new(AtomicUsize::new(0));
    let host_a = HaliwellBuilder::in_memory()
        .supply_handled("kv", Arc::new(()), vec![offered("kv/get", Declaration::read(), Arc::clone(&calls_a), "A")])
        .expect("supply A")
        .build()
        .await
        .expect("build A");
    let host_b = HaliwellBuilder::in_memory()
        .supply_handled("kv", Arc::new(()), vec![offered("kv/get", Declaration::read(), Arc::clone(&calls_b), "B")])
        .expect("supply B")
        .build()
        .await
        .expect("build B");
    assert_ne!(host_a.install_principal(), host_b.install_principal());
    let kv_spec = ExtensionSpec::new("iso").with_services(vec![declared_service(
        "kv",
        &["/kv/get"],
        Some("read_only"),
        &[("get", "read_only")],
    )]);
    host_a.load_wasm(kv_spec.clone(), &wasm_v1, None, CogMetering::Fuel).await.expect("seat A");
    host_b.load_wasm(kv_spec, &wasm_v1, None, CogMetering::Fuel).await.expect("seat B");
    assert_eq!(host_a.ask(VerbAsk::new("iso", "a1", "read_kv", Datum::Text("k".into()))).await.expect("A"), Datum::Text("A:k".into()));
    assert_eq!(host_b.ask(VerbAsk::new("iso", "b1", "read_kv", Datum::Text("k".into()))).await.expect("B"), Datum::Text("B:k".into()));
    assert_eq!(calls_a.load(Ordering::SeqCst), 1);
    assert_eq!(calls_b.load(Ordering::SeqCst), 1);

    host_a.shutdown().await;
    host_b.shutdown().await;
    restarted.shutdown().await;
}
```

### Integration Test Suite Entry

<a name="chunk-embedded-test-suite-main"></a><sub>[`tests/embedded/main.rs`](../../crates/x0k-cell-hosting/tests/embedded/main.rs) · `#embedded-test-suite-main`</sub>

```rust {#embedded-test-suite-main file="tests/embedded/main.rs"}
//! Integration test suite for `x0k-cell-hosting`: carried-cell spine tests
//! (`carried`, gated on `x0k-spine`) and the standalone `EmbeddedHaliwell`
//! conformance & security suite (`embedded_host`, gated on `wasm`).
#[cfg(feature = "x0k-spine")]
mod carried;
#[cfg(feature = "wasm")]
mod embedded_host;
```
