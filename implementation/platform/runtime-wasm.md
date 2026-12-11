# The WebAssembly runtime adapter

```turtle folio:document
implementation:platform\/runtime-wasm a x0k:Implementation ;
    x0k:status "draft" ;
    x0k:summary "The WebAssembly runtime adapter." ;
    x0k:concerns "runtime", "wasm", "haliwell", "cogs", "sandbox", "arena" ;
    x0k:cites implementation:platform\/runtime,
        implementation:platform\/runtime-adapters,
        implementation:platform\/runtime-plan,
        implementation:platform\/datum-arena,
        implementation:malleable-runtime\/wasm-value-runtime ;
    x0k:implements architecture:core-and-edges,
        architecture:agents\/harness-abstraction ;
    x0k:motivatedBy intent:1b66abcc-9379-dab6-244b-4aae2b90c4f4 ;
    folio:tangleCrate "crates/x0k-runtime-wasm" ;
    folio:tangleRoot "src/lib.rs" .
```

Haliwell's machine (`platform/runtime.md`) executes any cog whose runtime
implements `x0k_runtime::adapter::{Adapter, Instance}`
(`platform/runtime-adapters.md`). `x0k-runtime-plan` implements that trait for
PLAN/Gallowglass bodies. This chapter is its WebAssembly sibling,
`x0k-runtime-wasm`, and also owns x0k's process-wide `wasmtime` engine
infrastructure:

- **One shared engine infrastructure** (`shared_engine`, `cached_module`,
  `enable_incremental_compilation`, `engine_for_target`): Cranelift 128 MiB
  on-disk `FunctionCache` (`x0k-budgeted-dir`), content-addressed (`blake3`)
  `MODULE_CACHE`, and `X0K_SURFACE_ENGINE_TARGET` / iOS `pulley64` target
  selection. `x0k-surface-host` delegates here rather than maintaining a second
  `wasmtime::Engine`.
- **Per-slice metering policy (`Metering`):**
  - `Metering::Fuel` (`wasm.fuel`) compiles with `consume_fuel(true)` for
    deterministic, replay-exact Haliwell cell folds and effectful cogs.
  - `Metering::Epoch` (`wasm.epoch_ms`) compiles with `epoch_interruption(true)`
    and `consume_fuel(false)` for near-native interactive UI cogs and surfaces,
    guarded by a lightweight 10 ms epoch ticker thread.
- **Zero-copy `DatumArena` linear-memory ABI** (`x0k_datum::arena`): step
  envelopes cross as flat, validated binary slabs with full `Datum` fidelity
  (arbitrary integers, raw bytes, value/capability references, exact floats)
  and zero JSON serialization.
- **Warm `Store` reuse for pure cogs:** a pure module exporting optional
  `cog_reset()` reuses its instantiated `Store`, linear memory, typed exports,
  and `DatumArenaBuilder` buffers across invocations via
  `WasmProgram::eval_pure`.

## Guest ABI: pure step-machine over `DatumArena`

A WASM cog is admitted import-free: zero WASI, zero ambient filesystem or
network imports, and unshared wasm32 linear memory capped at 64 MiB. Every
external effect crosses Haliwell's `Op::Issue` / `Op::Withdraw` / `Then::Wait`
/ `Then::Check` / `Resume::Heard` state machine as data:

- **Required exports:**
  - `memory` — unshared wasm32 linear memory.
  - `cog_alloc(len: i32) -> i32` — allocate `len` bytes in linear memory for
    the host to write the next step's `DatumArena` input slab.
  - `cog_step(ptr: i32, len: i32) -> i64` — advance the cog one step; returns
    `(out_ptr << 32) | out_len` pointing to a `DatumArena` step response in
    linear memory.
- **Optional export:**
  - `cog_reset()` — reset scratch allocator buffers for pure stateless cogs so
    the host can reuse a warm `Store` across frames without re-instantiating
    linear memory.
- **Step input `DatumArena` (root `Map` written by host):**
  - `{"resume": "begin", "input": <Datum>, "handles": [{"handle": 0, "name": "fs", "interface": "fs"}], "next_ticket": 1}`
  - `{"resume": "continue"}`
  - `{"resume": "heard", "ticket": 1, "ok": <Datum>}` or `{"resume": "heard", "ticket": 1, "err": {"kind": "...", "detail": "..."}}`
  - `{"resume": "ready", "tickets": [1]}`
  - `{"resume": "refused", "why": "..."}`
  - `{"resume": "interrupted", "why": "..."}`
- **Step output `DatumArena` (root `Map` returned by `cog_step`):**
  - Single-effect shorthand: `{"call": {"interface": "fs", "op": "read", "arg": <Datum>}}`
    (or `"handle": 0`) — issues the effect under the next ticket and waits on
    that ticket.
  - Full Haliwell protocol: `{"ops": [{"issue": {...}}, {"withdraw": 1}], "then": {"wait": [1]}}`
    (where `then` is `{"wait": [...]}`, `{"check": [...]}`, `"exhausted"`,
    `{"finished": <Datum>}`, or `{"faulted": "..."}`).
  - Terminal shorthand: `{"finished": <Datum>}` or `{"faulted": "..."}`.

## What must hold

- A stateful WASM cog executing multiple effects through `x0k_runtime::Machine`
  recovers from a crash at every command boundary (`crash_everywhere`) to the
  same terminal value without performing any effect twice, preserving its
  `ClosurePin`.
- `ClosurePin` depends on the WASM module bytes, input, and install bindings
  (and order), and is invariant to admission nonce and grant changes.
- Admission refuses any WASM module declaring host imports or missing
  `memory`/`cog_alloc`/`cog_step`.
- Guest traps, fuel exhaustion (`Metering::Fuel`), and epoch timeouts
  (`Metering::Epoch`) fault cleanly (`Then::Faulted`) without crashing the host
  process.
- Warm `Store` reuse (`cog_reset`) runs repeated pure invocations without
  re-instantiation or leaking linear memory, and recovers cleanly if a call
  traps.
- The shared engine supports Cranelift incremental `FunctionCache` (bounded by
  `BudgetedDir`), content-hashed `MODULE_CACHE`, and `pulley64` compilation.

<a name="chunk-manifest"></a><sub>[`Cargo.toml`](../../crates/x0k-runtime-wasm/Cargo.toml) · `#manifest`</sub>

```toml {#manifest file="Cargo.toml"}
[package]
name = "x0k-runtime-wasm"
version = "0.1.0"
edition = { workspace = true }
license = "MIT"
description = "The machine's WebAssembly adapter and shared wasmtime engine: fuel- and epoch-metered cogs speaking DatumArena over linear memory."
repository = "https://github.com/0k-dot-computer/x0k-haliwell"
readme = "../../README.md"
keywords = ["haliwell", "wasm", "wasmtime", "capabilities", "sandbox"]

[dependencies]
blake3 = "1"
tracing = { workspace = true }
wasmtime = { version = "48", features = ["pulley", "incremental-cache"] }
x0k-budgeted-dir = { path = "../x0k-budgeted-dir", version = "0.1.0" }
x0k-runtime = { path = "../x0k-runtime", version = "0.1.0" }
x0k-runtime-contract = { path = "../x0k-runtime-contract", version = "0.1.0" }

[dev-dependencies]
tempfile = "3"
wat = "1"
x0k-runtime = { path = "../x0k-runtime", features = ["sim"] , version = "0.1.0" }
```

<a name="chunk-lib"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-wasm/src/lib.rs) · `#lib`</sub>

```rust {#lib file="src/lib.rs"}
//! The WebAssembly adapter and shared `wasmtime` engine
//! (`corpora/x0k/implementation/platform/runtime-wasm.md`):
//! fuel- and epoch-metered `wasmtime` cogs speaking flat zero-copy
//! `x0k_datum::arena::DatumArena` slabs over linear memory.

use std::borrow::Cow;
use std::collections::{BTreeMap, HashMap, VecDeque};
use std::path::{Path, PathBuf};
use std::sync::atomic::{AtomicUsize, Ordering};
use std::sync::{Arc, Mutex, OnceLock};
use std::time::Duration;

use wasmtime::{
    CacheStore, Config, Engine, ExternType, Instance as WasmtimeInstance, Memory, Module, Store,
    StoreLimits, StoreLimitsBuilder, TypedFunc, ValType,
};
use x0k_budgeted_dir::BudgetedDir;
use x0k_runtime::adapter::EffectFailure;
use x0k_runtime::budget::{Budget, Units};
use x0k_runtime::ids::{ClosurePin, Handle, InterfacePin, Now, OpName, Tag, Ticket};
use x0k_runtime::install::{Install, Table};
use x0k_runtime::machine::{CogSpec, Command, Event, Machine, Status};
use x0k_runtime::row::{AttemptResult, Ended};
use x0k_runtime::{
    eval_pure, Adapter, AdapterCaps, Fault, Instance, NativeAdapter, NativeProgram, Op, Resume,
    Step, Then,
};
use x0k_runtime_contract::arena::{DatumArenaBuilder, DatumArenaView, DatumRef, NodeId};
use x0k_runtime_contract::Datum;

/// The fuel unit deterministic WASM cogs are counted in.
pub const WASM_FUEL: &str = "wasm.fuel";
/// The wall-clock timeout unit (milliseconds) epoch-metered UI cogs are bounded by.
pub const WASM_EPOCH_MS: &str = "wasm.epoch_ms";
/// Maximum admitted WASM binary size (8 MiB).
pub const MAX_MODULE_BYTES: usize = 8 * 1024 * 1024;
/// Maximum linear memory a WASM cog instance may allocate (64 MiB).
pub const MAX_MEMORY_BYTES: usize = 64 * 1024 * 1024;
/// Maximum `DatumArena` payload crossing `cog_step` in one direction (8 MiB).
pub const MAX_IO_BYTES: usize = 8 * 1024 * 1024;
/// Default per-step fuel allowance when the slice does not specify `wasm.fuel`.
pub const DEFAULT_STEP_FUEL: u64 = 50_000_000;
/// Default per-step wall-clock deadline (ms) for `Metering::Epoch` cogs.
pub const DEFAULT_STEP_EPOCH_MS: u64 = 500;
/// Resolution of the shared epoch ticker thread (ms per tick).
pub const EPOCH_TICK_MS: u64 = 10;

/// Execution metering policy for a compiled WebAssembly module.
#[derive(Clone, Copy, Debug, PartialEq, Eq, Hash)]
pub enum Metering {
    /// Deterministic instruction fuel accounting (`consume_fuel(true)`).
    /// Required for audited, replayed Haliwell cogs and cell folds.
    Fuel,
    /// Low-overhead wall-clock epoch interruption (`epoch_interruption(true)`,
    /// `consume_fuel(false)`). Avoids per-basic-block fuel decrement overhead
    /// for interactive UI projection and render cogs.
    Epoch,
}

/// Resource ceilings enforced on an admitted WebAssembly module and its instances.
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub struct WasmLimits {
    /// Maximum admitted `.wasm` module size in bytes.
    pub max_module_bytes: usize,
    /// Maximum linear memory a single instance may grow to, in bytes.
    pub max_memory_bytes: usize,
    /// Maximum `DatumArena` payload crossing `cog_step` in either direction, in bytes.
    pub max_io_bytes: usize,
    /// Default per-step fuel budget when the slice does not specify `wasm.fuel`.
    pub default_step_fuel: u64,
    /// Default per-step wall-clock deadline (ms) for `Metering::Epoch` cogs.
    pub default_step_epoch_ms: u64,
}

impl Default for WasmLimits {
    fn default() -> Self {
        Self {
            max_module_bytes: MAX_MODULE_BYTES,
            max_memory_bytes: MAX_MEMORY_BYTES,
            max_io_bytes: MAX_IO_BYTES,
            default_step_fuel: DEFAULT_STEP_FUEL,
            default_step_epoch_ms: DEFAULT_STEP_EPOCH_MS,
        }
    }
}

impl WasmLimits {
    /// Clamp `self` so no field exceeds `ceiling`.
    pub fn clamped_to(self, ceiling: WasmLimits) -> Self {
        Self {
            max_module_bytes: self.max_module_bytes.min(ceiling.max_module_bytes),
            max_memory_bytes: self.max_memory_bytes.min(ceiling.max_memory_bytes),
            max_io_bytes: self.max_io_bytes.min(ceiling.max_io_bytes),
            default_step_fuel: self.default_step_fuel.min(ceiling.default_step_fuel),
            default_step_epoch_ms: self.default_step_epoch_ms.min(ceiling.default_step_epoch_ms),
        }
    }
}

/// Codegen / execution engine selected for WebAssembly modules.
#[derive(Clone, Copy, Debug, PartialEq, Eq, Hash)]
pub enum WasmEngineMode {
    /// Native Cranelift JIT compilation (fast execution; requires JIT pages on hardened platforms).
    Cranelift,
    /// Portable `pulley64` bytecode interpreter (zero executable JIT pages required).
    Pulley,
}

impl WasmEngineMode {
    /// Canonical lowercase label (`"cranelift"` or `"pulley"`).
    pub const fn as_str(self) -> &'static str {
        match self {
            Self::Cranelift => "cranelift",
            Self::Pulley => "pulley",
        }
    }

    /// Host default: `Pulley` on iOS or when `X0K_SURFACE_ENGINE_TARGET` requests pulley,
    /// otherwise `Cranelift`.
    pub fn default_for_host() -> Self {
        match configured_engine_target().as_deref() {
            Some(t) if t.starts_with("pulley") => Self::Pulley,
            _ => Self::Cranelift,
        }
    }

    fn target_str(self) -> Option<&'static str> {
        match self {
            Self::Cranelift => None,
            Self::Pulley => Some("pulley64"),
        }
    }
}

impl Default for WasmEngineMode {
    fn default() -> Self {
        Self::default_for_host()
    }
}

// ============================================================================
// Shared Engine, Incremental Cranelift FunctionCache, Module Cache, Pulley64
// ============================================================================

/// Env var naming an explicit wasmtime codegen target (e.g. `pulley64`).
pub const ENGINE_TARGET_ENV: &str = "X0K_SURFACE_ENGINE_TARGET";

/// Byte budget for the on-disk Cranelift incremental function cache (128 MiB).
const FUNCTION_CACHE_BUDGET: u64 = 128 << 20;

static SHARED_FUEL_ENGINE: OnceLock<Engine> = OnceLock::new();
static SHARED_EPOCH_ENGINE: OnceLock<Engine> = OnceLock::new();
#[derive(Debug, Clone)]
struct EngineInitError(String);

static SHARED_CRANELIFT_FUEL_ENGINE: OnceLock<Result<Engine, EngineInitError>> = OnceLock::new();
static SHARED_CRANELIFT_EPOCH_ENGINE: OnceLock<Result<Engine, EngineInitError>> = OnceLock::new();
static SHARED_PULLEY_FUEL_ENGINE: OnceLock<Result<Engine, EngineInitError>> = OnceLock::new();
static SHARED_PULLEY_EPOCH_ENGINE: OnceLock<Result<Engine, EngineInitError>> = OnceLock::new();
static FUNCTION_CACHE_DIR: OnceLock<PathBuf> = OnceLock::new();
static FUNCTION_CACHE: OnceLock<Option<Arc<FunctionCache>>> = OnceLock::new();

#[allow(clippy::type_complexity)]
static MODULE_CACHE: OnceLock<Mutex<HashMap<([u8; 32], Option<WasmEngineMode>, Metering), Arc<Module>>>> = OnceLock::new();

/// Keep every function the shared engines compile in `dir`, so an edited guest
/// recompiles only the functions whose code changed. Must be called before the
/// first engine compilation; returns `false` if already initialized.
pub fn enable_incremental_compilation(dir: impl Into<PathBuf>) -> bool {
    let dir = dir.into();
    if SHARED_FUEL_ENGINE.get().is_some() || SHARED_EPOCH_ENGINE.get().is_some() {
        tracing::warn!(
            dir = %dir.display(),
            "wasm.engine.function_cache: an engine already compiled, so no function cache"
        );
        return false;
    }
    FUNCTION_CACHE_DIR.set(dir).is_ok()
}

/// Cranelift's on-disk incremental compilation cache, bounded by `BudgetedDir`.
#[derive(Debug)]
struct FunctionCache {
    dir: BudgetedDir,
    hits: AtomicUsize,
    inserts: AtomicUsize,
}

impl FunctionCache {
    fn open(dir: PathBuf, budget: u64) -> std::io::Result<Self> {
        let dir =
            BudgetedDir::open(dir, budget, |name| std::path::Path::new(name).extension().is_none())?;
        Ok(Self {
            dir,
            hits: AtomicUsize::new(0),
            inserts: AtomicUsize::new(0),
        })
    }

    fn entry_name(key: &[u8]) -> String {
        blake3::hash(key).to_hex().to_string()
    }
}

impl CacheStore for FunctionCache {
    fn get(&self, key: &[u8]) -> Option<Cow<'_, [u8]>> {
        let bytes = self.dir.read(&Self::entry_name(key))?;
        self.hits.fetch_add(1, Ordering::Relaxed);
        Some(Cow::Owned(bytes))
    }

    fn insert(&self, key: &[u8], value: Vec<u8>) -> bool {
        let name = Self::entry_name(key);
        if let Err(error) = self.dir.insert(&name, &value) {
            tracing::debug!(%error, entry = %name, "wasm.engine.function_cache: insert failed");
            return false;
        }
        self.inserts.fetch_add(1, Ordering::Relaxed);
        true
    }
}

/// The active engine codegen target: env override when set, else `pulley64` on
/// iOS (where writable+executable JIT pages are forbidden), else `None` (host JIT).
pub fn configured_engine_target() -> Option<String> {
    if let Ok(target) = std::env::var(ENGINE_TARGET_ENV) {
        let target = target.trim().to_string();
        if !target.is_empty() {
            return Some(target);
        }
    }
    if cfg!(target_os = "ios") {
        return Some("pulley64".to_string());
    }
    None
}

fn shared_function_cache() -> Option<Arc<FunctionCache>> {
    FUNCTION_CACHE
        .get_or_init(|| {
            FUNCTION_CACHE_DIR.get().and_then(|dir| {
                match FunctionCache::open(dir.clone(), FUNCTION_CACHE_BUDGET) {
                    Ok(functions) => {
                        tracing::info!(dir = %dir.display(), "wasm.engine.function_cache");
                        Some(Arc::new(functions))
                    }
                    Err(error) => {
                        tracing::warn!(
                            %error,
                            dir = %dir.display(),
                            "wasm.engine.function_cache: unusable, compiling modules whole"
                        );
                        None
                    }
                }
            })
        })
        .clone()
}

fn engine_with(
    target: Option<&str>,
    metering: Metering,
    functions: Option<Arc<FunctionCache>>,
) -> Result<Engine, Fault> {
    let mut config = Config::new();
    match metering {
        Metering::Fuel => {
            config.consume_fuel(true);
        }
        Metering::Epoch => {
            config.epoch_interruption(true);
        }
    }
    if let Some(target) = target {
        config.target(target).map_err(|err| {
            Fault(format!("engine target {target:?} is not compiled into this wasmtime build: {err}"))
        })?;
    }
    if let Some(functions) = functions {
        config
            .enable_incremental_compilation(functions)
            .map_err(|err| Fault(format!("failed to enable Cranelift function cache: {err}")))?;
    }
    Engine::new(&config).map_err(|err| Fault(format!("failed to construct wasmtime engine: {err}")))
}

/// Construct an isolated `wasmtime::Engine` for an explicit target and metering policy.
pub fn engine_for_target(target: Option<&str>, metering: Metering) -> Result<Engine, Fault> {
    engine_with(target, metering, None)
}

fn spawn_epoch_ticker(engine: Engine) {
    let _ = std::thread::Builder::new()
        .name("x0k-wasm-epoch".to_string())
        .spawn(move || loop {
            std::thread::sleep(Duration::from_millis(EPOCH_TICK_MS));
            engine.increment_epoch();
        });
}

/// Process-wide `wasmtime::Engine` for the requested [`Metering`] policy.
pub fn shared_engine(metering: Metering) -> &'static Engine {
    match metering {
        Metering::Fuel => SHARED_FUEL_ENGINE.get_or_init(|| {
            let target = configured_engine_target();
            if let Some(ref t) = target {
                tracing::info!(engine.target = %t, metering = "fuel", "wasm.engine.target");
            }
            engine_with(target.as_deref(), Metering::Fuel, shared_function_cache())
                .expect("construct fuel-metered wasmtime engine")
        }),
        Metering::Epoch => SHARED_EPOCH_ENGINE.get_or_init(|| {
            let target = configured_engine_target();
            if let Some(ref t) = target {
                tracing::info!(engine.target = %t, metering = "epoch", "wasm.engine.target");
            }
            let engine = engine_with(target.as_deref(), Metering::Epoch, shared_function_cache())
                .expect("construct epoch-metered wasmtime engine");
            spawn_epoch_ticker(engine.clone());
            engine
        }),
    }
}

/// Obtain the process-wide `wasmtime::Engine` for an explicit [`WasmEngineMode`]
/// and [`Metering`] policy, returning `Err` rather than panicking if the target
/// cannot be initialized on the current platform (e.g. Cranelift without JIT).
pub fn try_shared_engine_for(
    mode: WasmEngineMode,
    metering: Metering,
) -> Result<&'static Engine, Fault> {
    let slot = match (mode, metering) {
        (WasmEngineMode::Cranelift, Metering::Fuel) => &SHARED_CRANELIFT_FUEL_ENGINE,
        (WasmEngineMode::Cranelift, Metering::Epoch) => &SHARED_CRANELIFT_EPOCH_ENGINE,
        (WasmEngineMode::Pulley, Metering::Fuel) => &SHARED_PULLEY_FUEL_ENGINE,
        (WasmEngineMode::Pulley, Metering::Epoch) => &SHARED_PULLEY_EPOCH_ENGINE,
    };
    let built = slot.get_or_init(|| {
        let functions = match mode {
            WasmEngineMode::Cranelift => shared_function_cache(),
            WasmEngineMode::Pulley => None,
        };
        let engine = engine_with(mode.target_str(), metering, functions).map_err(|f| EngineInitError(f.0))?;
        if metering == Metering::Epoch {
            spawn_epoch_ticker(engine.clone());
        }
        Ok(engine)
    });
    built.as_ref().map_err(|err| Fault(err.0.clone()))
}

/// Compile or retrieve a cached `wasmtime::Module` keyed by `(blake3(bytes), mode, metering)`.
pub fn cached_module_for(
    wasm_bytes: &[u8],
    mode: Option<WasmEngineMode>,
    metering: Metering,
) -> Result<Arc<Module>, Fault> {
    let digest: [u8; 32] = blake3::hash(wasm_bytes).into();
    let key = (digest, mode, metering);
    let cache = MODULE_CACHE.get_or_init(|| Mutex::new(HashMap::new()));
    {
        let guard = cache.lock().expect("wasm module cache mutex poisoned");
        if let Some(module) = guard.get(&key) {
            tracing::debug!(wasm.module.cache = "hit", ?mode, ?metering, "wasm.module.cache");
            return Ok(Arc::clone(module));
        }
    }
    let engine = match mode {
        Some(m) => try_shared_engine_for(m, metering)?,
        None => shared_engine(metering),
    };
    let module = Module::new(engine, wasm_bytes)
        .map_err(|err| Fault(format!("failed to compile wasm module: {err}")))?;
    let module = Arc::new(module);
    let mut guard = cache.lock().expect("wasm module cache mutex poisoned");
    let entry = guard.entry(key).or_insert_with(|| Arc::clone(&module));
    tracing::info!(wasm.module.cache = "miss", ?mode, ?metering, "wasm.module.cache");
    Ok(Arc::clone(entry))
}

/// Compile or retrieve a cached `wasmtime::Module` keyed by `(blake3(bytes), metering)`.
/// Accepts both binary `.wasm` modules and WAT text.
pub fn cached_module(wasm_bytes: &[u8], metering: Metering) -> Result<Arc<Module>, Fault> {
    cached_module_for(wasm_bytes, None, metering)
}

// ============================================================================
// Admitted WASM Cog Program + Warm Pure Store Pool
// ============================================================================

fn check_func(
    module: &Module,
    name: &str,
    params: &[ValType],
    results: &[ValType],
) -> Result<(), Fault> {
    let Some(ExternType::Func(ty)) = module.get_export(name) else {
        return Err(Fault(format!("wasm cog is missing required export `{name}`")));
    };
    let same = |a: Vec<ValType>, b: &[ValType]| {
        a.len() == b.len()
            && a.iter().zip(b).all(|(x, y)| {
                matches!((x, y), (ValType::I32, ValType::I32) | (ValType::I64, ValType::I64))
            })
    };
    if !same(ty.params().collect(), params) || !same(ty.results().collect(), results) {
        return Err(Fault(format!("wasm cog export `{name}` has an invalid signature")));
    }
    Ok(())
}

fn has_optional_reset(module: &Module) -> bool {
    match module.get_export("cog_reset") {
        Some(ExternType::Func(ty)) => ty.params().len() == 0 && ty.results().len() == 0,
        _ => false,
    }
}

struct WarmPureStore {
    store: Store<StoreLimits>,
    memory: Memory,
    alloc: TypedFunc<i32, i32>,
    step: TypedFunc<(i32, i32), i64>,
    reset: TypedFunc<(), ()>,
    builder: DatumArenaBuilder,
    in_buf: Vec<u8>,
    out_buf: Vec<u8>,
}

/// An admitted, compiled WebAssembly cog module.
#[derive(Clone)]
pub struct WasmProgram {
    module: Arc<Module>,
    digest: String,
    metering: Metering,
    engine_mode: Option<WasmEngineMode>,
    limits: WasmLimits,
    has_reset: bool,
    warm_pure: Arc<Mutex<Option<WarmPureStore>>>,
}

impl WasmProgram {
    /// Admit and compile a WebAssembly module under deterministic fuel metering
    /// (`Metering::Fuel`). Refuses any module with host imports or missing
    /// `memory`/`cog_alloc`/`cog_step`.
    pub fn from_bytes(bytes: &[u8]) -> Result<Self, Fault> {
        Self::from_bytes_with_metering(bytes, Metering::Fuel)
    }

    /// Admit and compile a WebAssembly module under low-overhead epoch
    /// interruption (`Metering::Epoch`), recommended for interactive UI cogs.
    pub fn from_bytes_epoch(bytes: &[u8]) -> Result<Self, Fault> {
        Self::from_bytes_with_metering(bytes, Metering::Epoch)
    }

    /// Admit and compile a WebAssembly module with an explicit [`Metering`] policy.
    pub fn from_bytes_with_metering(bytes: &[u8], metering: Metering) -> Result<Self, Fault> {
        Self::admit_bytes(bytes, metering, None, WasmLimits::default())
    }

    /// Admit and compile a WebAssembly module with explicit [`Metering`],
    /// [`WasmEngineMode`], and [`WasmLimits`].
    pub fn from_bytes_with_config(
        bytes: &[u8],
        metering: Metering,
        engine_mode: WasmEngineMode,
        limits: WasmLimits,
    ) -> Result<Self, Fault> {
        Self::admit_bytes(bytes, metering, Some(engine_mode), limits)
    }

    fn admit_bytes(
        bytes: &[u8],
        metering: Metering,
        engine_mode: Option<WasmEngineMode>,
        limits: WasmLimits,
    ) -> Result<Self, Fault> {
        if bytes.len() > limits.max_module_bytes {
            return Err(Fault(format!(
                "wasm cog binary ({} bytes) exceeds limit ({})",
                bytes.len(),
                limits.max_module_bytes
            )));
        }
        let module = cached_module_for(bytes, engine_mode, metering)?;
        if let Some(imp) = module.imports().next() {
            return Err(Fault(format!(
                "wasm cog must be import-free (effects cross Haliwell steps); found import `{}::{}`",
                imp.module(),
                imp.name()
            )));
        }
        match module.get_export("memory") {
            Some(ExternType::Memory(m)) if !m.is_64() && !m.is_shared() => {}
            _ => return Err(Fault("wasm cog must export unshared wasm32 `memory`".into())),
        }
        check_func(&module, "cog_alloc", &[ValType::I32], &[ValType::I32])?;
        check_func(&module, "cog_step", &[ValType::I32, ValType::I32], &[ValType::I64])?;
        let has_reset = has_optional_reset(&module);
        let digest = format!("b3:{}", blake3::hash(bytes).to_hex());
        Ok(Self {
            module,
            digest,
            metering,
            engine_mode,
            limits,
            has_reset,
            warm_pure: Arc::new(Mutex::new(None)),
        })
    }

    fn engine(&self) -> Result<&'static Engine, Fault> {
        match self.engine_mode {
            Some(mode) => try_shared_engine_for(mode, self.metering),
            None => Ok(shared_engine(self.metering)),
        }
    }

    /// Content digest (`b3:<hex>`) of the admitted module bytes.
    pub fn digest(&self) -> &str {
        &self.digest
    }

    /// The metering policy this program was compiled under.
    pub fn metering(&self) -> Metering {
        self.metering
    }

    /// Resource ceilings enforced for instances of this program.
    pub fn limits(&self) -> WasmLimits {
        self.limits
    }

    /// Explicit engine mode selected for this program, or the host default.
    pub fn engine_mode(&self) -> WasmEngineMode {
        self.engine_mode.unwrap_or_else(WasmEngineMode::default_for_host)
    }

    /// Whether the module exports `cog_reset()` for warm `Store` reuse.
    pub fn has_reset(&self) -> bool {
        self.has_reset
    }

    fn arm_store_with_limits(
        store: &mut Store<StoreLimits>,
        metering: Metering,
        limits: &WasmLimits,
        slice: &Units,
    ) -> Result<u64, Fault> {
        match metering {
            Metering::Fuel => {
                let allowance = slice.0.get(WASM_FUEL).copied().unwrap_or(limits.default_step_fuel);
                store
                    .set_fuel(allowance)
                    .map_err(|err| Fault(format!("failed to set wasm fuel: {err}")))?;
                Ok(allowance)
            }
            Metering::Epoch => {
                let ms = slice.0.get(WASM_EPOCH_MS).copied().unwrap_or(limits.default_step_epoch_ms);
                let ticks = ms.div_ceil(EPOCH_TICK_MS).max(1);
                store.set_epoch_deadline(ticks);
                Ok(ticks)
            }
        }
    }

    fn new_warm_pure(&self) -> Result<WarmPureStore, Fault> {
        let limits = StoreLimitsBuilder::new()
            .memory_size(self.limits.max_memory_bytes)
            .instances(1)
            .tables(4)
            .build();
        let mut store = Store::new(self.engine()?, limits);
        store.limiter(|lim| lim);
        Self::arm_store_with_limits(&mut store, self.metering, &self.limits, &Units::default())?;

        let instance = WasmtimeInstance::new(&mut store, &self.module, &[])
            .map_err(|err| Fault(format!("failed to instantiate warm wasm cog: {err}")))?;
        let memory = instance
            .get_memory(&mut store, "memory")
            .ok_or_else(|| Fault("wasm cog missing `memory` export at instantiation".into()))?;
        let alloc = instance
            .get_typed_func::<i32, i32>(&mut store, "cog_alloc")
            .map_err(|err| Fault(format!("wasm cog missing `cog_alloc`: {err}")))?;
        let step = instance
            .get_typed_func::<(i32, i32), i64>(&mut store, "cog_step")
            .map_err(|err| Fault(format!("wasm cog missing `cog_step`: {err}")))?;
        let reset = instance
            .get_typed_func::<(), ()>(&mut store, "cog_reset")
            .map_err(|err| Fault(format!("wasm cog missing `cog_reset`: {err}")))?;

        Ok(WarmPureStore {
            store,
            memory,
            alloc,
            step,
            reset,
            builder: DatumArenaBuilder::with_capacity(256, 4096),
            in_buf: Vec::with_capacity(4096),
            out_buf: Vec::with_capacity(4096),
        })
    }

    /// Try evaluating a WASM cog in one pure step directly over warm
    /// `DatumArena` buffers without constructing intermediate owned [`Datum`]
    /// trees.
    ///
    /// Returns `Ok(Some(r))` if the cog finished in one step, or `Ok(None)` if
    /// the module does not export `cog_reset()` or requested host effects
    /// (allowing the caller to fall back to the full effectful Haliwell loop).
    pub fn try_eval_pure_arena<R>(
        &self,
        build_input: impl FnOnce(&mut DatumArenaBuilder) -> NodeId,
        slice: &Units,
        read_output: impl FnOnce(DatumRef<'_>) -> Result<R, Fault>,
    ) -> Result<Option<R>, Fault> {
        if !self.has_reset {
            return Ok(None);
        }

        let mut guard = self
            .warm_pure
            .lock()
            .expect("warm pure wasm store mutex poisoned");
        let mut warm = match guard.take() {
            Some(existing) => existing,
            None => self.new_warm_pure()?,
        };

        let run_result = (|| -> Result<Option<R>, Fault> {
            Self::arm_store_with_limits(&mut warm.store, self.metering, &self.limits, slice)?;
            warm.reset
                .call(&mut warm.store, ())
                .map_err(|err| Fault(format!("wasm cog_reset trapped: {err}")))?;

            warm.builder.clear();
            let resume_node = warm.builder.text("begin");
            let input_node = build_input(&mut warm.builder);
            let handles_node = warm.builder.list(&[]);
            let next_ticket_node = warm.builder.u64(0);
            let root = warm.builder.map_sorted(&[
                ("handles", handles_node),
                ("input", input_node),
                ("next_ticket", next_ticket_node),
                ("resume", resume_node),
            ]);
            warm.builder.finish_into(root, &mut warm.in_buf);

            if warm.in_buf.len() > self.limits.max_io_bytes {
                return Err(Fault(format!(
                    "step input ({} bytes) exceeds limit",
                    warm.in_buf.len()
                )));
            }
            let len = i32::try_from(warm.in_buf.len())
                .map_err(|_| Fault("step input length overflow".into()))?;
            let ptr = warm
                .alloc
                .call(&mut warm.store, len)
                .map_err(|err| Fault(format!("wasm cog_alloc trapped: {err}")))?;
            let start = usize::try_from(ptr)
                .map_err(|_| Fault("wasm cog_alloc returned negative pointer".into()))?;
            warm.memory
                .write(&mut warm.store, start, &warm.in_buf)
                .map_err(|err| Fault(format!("wasm memory write failed: {err}")))?;

            let packed = warm
                .step
                .call(&mut warm.store, (ptr, len))
                .map_err(|err| Fault(format!("wasm cog_step trapped: {err}")))?;
            let out_ptr = ((packed as u64) >> 32) as usize;
            let out_len = ((packed as u64) & 0xffff_ffff) as usize;
            if out_len > self.limits.max_io_bytes {
                return Err(Fault(format!(
                    "wasm cog_step output ({out_len} bytes) exceeds limit"
                )));
            }
            warm.out_buf.resize(out_len, 0);
            warm.memory
                .read(&warm.store, out_ptr, &mut warm.out_buf)
                .map_err(|err| Fault(format!("wasm memory read failed: {err}")))?;

            let view = DatumArenaView::from_bytes(&warm.out_buf)
                .map_err(|err| Fault(format!("wasm cog_step returned invalid DatumArena: {err}")))?;
            let root = view.root();
            if let Some(finished) = root.get("finished") {
                return read_output(finished).map(Some);
            }
            if let Some(reason) = root.get("faulted").and_then(|v| v.as_str()) {
                return Err(Fault(reason.to_owned()));
            }
            if let Some(then) = root.get("then") {
                if let Some(finished) = then.get("finished") {
                    return read_output(finished).map(Some);
                }
                if let Some(reason) = then.get("faulted").and_then(|v| v.as_str()) {
                    return Err(Fault(reason.to_owned()));
                }
            }
            // Requested effects (or non-terminal step) — signal caller to use full loop.
            Ok(None)
        })();

        // Return the warm store to the pool on any clean non-trap exit.
        if run_result.is_ok() {
            *guard = Some(warm);
        }
        run_result
    }

    /// Evaluate a pure (effect-free) WASM cog directly on `DatumArena` buffers
    /// without constructing intermediate owned [`Datum`] trees on either side.
    pub fn eval_pure_arena<R>(
        &self,
        build_input: impl FnOnce(&mut DatumArenaBuilder) -> NodeId,
        slice: &Units,
        read_output: impl FnOnce(DatumRef<'_>) -> Result<R, Fault>,
    ) -> Result<R, Fault> {
        if !self.has_reset {
            let mut builder = DatumArenaBuilder::with_capacity(64, 1024);
            let input_id = build_input(&mut builder);
            let in_bytes = builder.finish(input_id);
            let input_datum = Datum::from_arena(&in_bytes)
                .map_err(|err| Fault(format!("invalid arena input: {err}")))?;
            let mut adapter = WasmAdapter;
            let out_datum = x0k_runtime::eval_pure(&mut adapter, self, &input_datum, slice)?;
            let out_bytes = out_datum.to_arena();
            let view = DatumArenaView::from_bytes(&out_bytes)
                .map_err(|err| Fault(format!("invalid arena output: {err}")))?;
            return read_output(view.root());
        }
        match self.try_eval_pure_arena(build_input, slice, read_output)? {
            Some(r) => Ok(r),
            None => Err(Fault(
                "pure wasm cog did not finish in one step (requested effects or malformed response)"
                    .into(),
            )),
        }
    }

    /// Evaluate a pure (effect-free) WASM cog on `input`.
    ///
    /// When the module exports `cog_reset()`, this reuses a warm `Store`,
    /// linear memory, and `DatumArenaBuilder` buffers across calls, avoiding
    /// per-frame `Store` instantiation and virtual-memory allocation.
    pub fn eval_pure(&self, input: &Datum, slice: &Units) -> Result<Datum, Fault> {
        self.eval_pure_arena(|b| b.encode_datum(input), slice, |out| Ok(out.to_datum()))
    }

    /// Current linear memory size (bytes) of the resident warm `Store`, if any.
    pub fn warm_memory_bytes(&self) -> Option<usize> {
        let guard = self.warm_pure.lock().expect("warm pure wasm store mutex poisoned");
        guard
            .as_ref()
            .map(|warm| warm.memory.data_size(&warm.store))
    }

    /// Verify the warm-`Store` isolation invariant across `cog_reset()`:
    ///
    /// Runs `step(input_a) -> step(input_b) -> step(input_a)` on the same warm
    /// `Store` and asserts byte-identical `DatumArena` output on `input_a`,
    /// then repeats `step(input_a)` four more times and asserts guest linear
    /// memory does not grow past its post-warmup watermark.
    ///
    /// Catches guest statics / `OnceLock` state not cleared by `cog_reset()`
    /// as well as bump allocators that forget to rewind on reset.
    pub fn verify_warm_reset_determinism(
        &self,
        input_a: &Datum,
        input_b: &Datum,
        slice: &Units,
    ) -> Result<(), Fault> {
        let first_a = self.eval_pure(input_a, slice)?;
        let first_bytes = first_a.to_arena();
        let _ = self.eval_pure(input_b, slice)?;
        let second_a = self.eval_pure(input_a, slice)?;
        let second_bytes = second_a.to_arena();
        if first_bytes != second_bytes {
            return Err(Fault(
                "wasm cog warm-store non-determinism across cog_reset: repeated step on identical input produced different DatumArena bytes"
                    .into(),
            ));
        }

        if self.has_reset {
            let baseline_mem = self.warm_memory_bytes().unwrap_or(0);
            for _ in 0..4 {
                let repeat_a = self.eval_pure(input_a, slice)?;
                if repeat_a.to_arena() != first_bytes {
                    return Err(Fault(
                        "wasm cog warm-store non-determinism across cog_reset: output drifted on repeated warm step"
                            .into(),
                    ));
                }
            }
            let after_mem = self.warm_memory_bytes().unwrap_or(0);
            if after_mem > baseline_mem {
                return Err(Fault(format!(
                    "wasm cog warm-store memory grew across cog_reset ({baseline_mem} -> {after_mem} bytes)"
                )));
            }
        }
        Ok(())
    }
}

// ============================================================================
// Haliwell Adapter & Stateful Instance
// ============================================================================

/// The WebAssembly runtime adapter for `x0k_runtime::Machine`.
#[derive(Clone, Copy, Debug, Default)]
pub struct WasmAdapter;

impl Adapter for WasmAdapter {
    type Program = WasmProgram;
    type Instance = WasmInstance;

    fn caps(&self) -> AdapterCaps {
        AdapterCaps {
            name: "wasm",
            units: &[WASM_FUEL, WASM_EPOCH_MS],
            contains_crashes: true,
            snapshots: true,
        }
    }

    fn close(
        &mut self,
        _named: &str,
        program: &Self::Program,
        input: &Datum,
        installs: &[Install],
    ) -> Result<ClosurePin, Fault> {
        let description = Datum::Map(BTreeMap::from([
            ("wasm".to_string(), Datum::Text(program.digest.clone())),
            ("input".to_string(), input.clone()),
            (
                "bindings".to_string(),
                Datum::List(installs.iter().map(Install::binding).collect()),
            ),
        ]));
        Ok(ClosurePin(format!("b3:{}", blake3::hash(&description.to_cbor()).to_hex())))
    }

    fn start(
        &mut self,
        program: &Self::Program,
        input: &Datum,
        table: &Table,
        next: Ticket,
    ) -> Result<Self::Instance, Fault> {
        let limits = StoreLimitsBuilder::new()
            .memory_size(program.limits.max_memory_bytes)
            .instances(1)
            .tables(4)
            .build();
        let mut store = Store::new(program.engine()?, limits);
        store.limiter(|lim| lim);
        WasmProgram::arm_store_with_limits(&mut store, program.metering, &program.limits, &Units::default())?;

        let instance = WasmtimeInstance::new(&mut store, &program.module, &[])
            .map_err(|err| Fault(format!("failed to instantiate wasm cog: {err}")))?;
        let memory = instance
            .get_memory(&mut store, "memory")
            .ok_or_else(|| Fault("wasm cog missing `memory` export at instantiation".into()))?;
        let alloc = instance
            .get_typed_func::<i32, i32>(&mut store, "cog_alloc")
            .map_err(|err| Fault(format!("wasm cog missing `cog_alloc`: {err}")))?;
        let step = instance
            .get_typed_func::<(i32, i32), i64>(&mut store, "cog_step")
            .map_err(|err| Fault(format!("wasm cog missing `cog_step`: {err}")))?;

        let mut by_name = BTreeMap::new();
        let mut by_pin = BTreeMap::new();
        let mut handle_descriptors = Vec::new();
        for (handle, install) in table.view() {
            by_name.entry(install.name.clone()).or_insert(handle);
            by_pin.entry(install.interface.clone()).or_insert(handle);
            handle_descriptors.push(HandleDescriptor {
                handle: handle.0,
                name: install.name.clone(),
                interface: install.interface.0.clone(),
            });
        }

        Ok(WasmInstance {
            store,
            metering: program.metering,
            limits: program.limits,
            memory,
            alloc,
            step,
            input: input.clone(),
            handles: handle_descriptors,
            by_name,
            by_pin,
            next,
            builder: DatumArenaBuilder::with_capacity(128, 2048),
            in_buf: Vec::with_capacity(2048),
            out_buf: Vec::with_capacity(2048),
        })
    }

    fn restore(
        &mut self,
        program: &Self::Program,
        table: &Table,
        snapshot: &[u8],
    ) -> Result<Self::Instance, Fault> {
        let datum = Datum::from_cbor(snapshot)
            .map_err(|err| Fault(format!("invalid wasm snapshot CBOR: {err:?}")))?;
        let Datum::Map(mut fields) = datum else {
            return Err(Fault("wasm snapshot must be a map".into()));
        };
        let next_raw = match fields.remove("next") {
            Some(Datum::Integer(i)) => i
                .to_u64()
                .and_then(|v| u32::try_from(v).ok())
                .ok_or_else(|| Fault("wasm snapshot next ticket overflow".into()))?,
            _ => return Err(Fault("wasm snapshot missing `next`".into())),
        };
        let input = fields.remove("input").unwrap_or(Datum::Null);
        let mem_len = match fields.remove("mem_len") {
            Some(Datum::Integer(i)) => i
                .to_u64()
                .and_then(|v| usize::try_from(v).ok())
                .ok_or_else(|| Fault("wasm snapshot mem_len overflow".into()))?,
            _ => return Err(Fault("wasm snapshot missing `mem_len`".into())),
        };
        let mem_prefix = match fields.remove("mem_prefix") {
            Some(Datum::Bytes(b)) => b,
            _ => return Err(Fault("wasm snapshot missing `mem_prefix`".into())),
        };
        if mem_len > program.limits.max_memory_bytes || mem_prefix.len() > mem_len {
            return Err(Fault("wasm snapshot linear memory exceeds configured limit".into()));
        }
        let mut instance = self.start(program, &input, table, Ticket(next_raw))?;
        let needed_pages = (mem_len as u64).div_ceil(65536);
        let current_pages = instance.memory.size(&instance.store);
        if needed_pages > current_pages {
            instance
                .memory
                .grow(&mut instance.store, needed_pages - current_pages)
                .map_err(|err| Fault(format!("failed to grow wasm memory during restore: {err}")))?;
        }
        let data = instance.memory.data_mut(&mut instance.store);
        data.fill(0);
        data[..mem_prefix.len()].copy_from_slice(&mem_prefix);
        Ok(instance)
    }
}

#[derive(Clone, Debug)]
struct HandleDescriptor {
    handle: u32,
    name: String,
    interface: String,
}

/// One running WebAssembly cog instance holding its linear memory across steps.
pub struct WasmInstance {
    store: Store<StoreLimits>,
    metering: Metering,
    limits: WasmLimits,
    memory: Memory,
    alloc: TypedFunc<i32, i32>,
    step: TypedFunc<(i32, i32), i64>,
    input: Datum,
    handles: Vec<HandleDescriptor>,
    by_name: BTreeMap<String, Handle>,
    by_pin: BTreeMap<InterfacePin, Handle>,
    next: Ticket,
    builder: DatumArenaBuilder,
    in_buf: Vec<u8>,
    out_buf: Vec<u8>,
}

impl WasmInstance {
    fn resolve_handle(&self, call: DatumRef<'_>, op: &str) -> Result<Handle, Fault> {
        if let Some(h) = call.get("handle").and_then(|v| v.as_u64()) {
            let handle = u32::try_from(h).map_err(|_| Fault("wasm effect handle overflow".into()))?;
            return Ok(Handle(handle));
        }
        let Some(name) = call.get("interface").and_then(|v| v.as_str()) else {
            return Err(Fault(format!(
                "wasm effect `{op}` named neither `handle` nor `interface`"
            )));
        };
        if let Some(&handle) = self.by_name.get(name) {
            return Ok(handle);
        }
        if let Some(&handle) = self.by_pin.get(&InterfacePin(name.to_string())) {
            return Ok(handle);
        }
        Err(Fault(format!("wasm effect `{op}` named unknown interface `{name}`")))
    }

    fn issue_op(&mut self, call: DatumRef<'_>) -> Result<(Ticket, Op), Fault> {
        let Some(op_name) = call.get("op").and_then(|v| v.as_str()) else {
            return Err(Fault("wasm effect call is missing string `op`".into()));
        };
        let handle = self.resolve_handle(call, op_name)?;
        let ticket = self.next;
        self.next = Ticket(
            self.next
                .0
                .checked_add(1)
                .ok_or_else(|| Fault("ticket overflow".into()))?,
        );
        let arg = call.get("arg").map_or(Datum::Null, |v| v.to_datum());
        let op = Op::Issue {
            ticket,
            handle,
            op: OpName(op_name.to_owned()),
            arg,
        };
        Ok((ticket, op))
    }

    fn encode_resume_into(&mut self, resume: Resume) {
        self.builder.clear();
        let root: NodeId = match resume {
            Resume::Begin => {
                let mut handle_ids = Vec::with_capacity(self.handles.len());
                for h in &self.handles {
                    let hn = self.builder.u64(u64::from(h.handle));
                    let iface = self.builder.text(&h.interface);
                    let name = self.builder.text(&h.name);
                    handle_ids.push(self.builder.map_sorted(&[
                        ("handle", hn),
                        ("interface", iface),
                        ("name", name),
                    ]));
                }
                let handles_node = self.builder.list(&handle_ids);
                let input_node = self.builder.encode_datum(&self.input);
                let next_ticket = self.builder.u64(u64::from(self.next.0));
                let resume_node = self.builder.text("begin");
                self.builder.map_sorted(&[
                    ("handles", handles_node),
                    ("input", input_node),
                    ("next_ticket", next_ticket),
                    ("resume", resume_node),
                ])
            }
            Resume::Continue => {
                let resume_node = self.builder.text("continue");
                self.builder.map_sorted(&[("resume", resume_node)])
            }
            Resume::Heard { ticket, result } => {
                let resume_node = self.builder.text("heard");
                let ticket_node = self.builder.u64(u64::from(ticket.0));
                match result {
                    Ok(effect_result) => {
                        let ok_node = self.builder.encode_datum(&effect_result.value);
                        self.builder.map_sorted(&[
                            ("ok", ok_node),
                            ("resume", resume_node),
                            ("ticket", ticket_node),
                        ])
                    }
                    Err(failure) => {
                        let (kind, detail) = failure_parts(&failure);
                        let detail_node = self.builder.text(&detail);
                        let kind_node = self.builder.text(kind);
                        let err_node = self
                            .builder
                            .map_sorted(&[("detail", detail_node), ("kind", kind_node)]);
                        self.builder.map_sorted(&[
                            ("err", err_node),
                            ("resume", resume_node),
                            ("ticket", ticket_node),
                        ])
                    }
                }
            }
            Resume::Ready { tickets } => {
                let resume_node = self.builder.text("ready");
                let ticket_ids: Vec<NodeId> =
                    tickets.into_iter().map(|t| self.builder.u64(u64::from(t.0))).collect();
                let tickets_node = self.builder.list(&ticket_ids);
                self.builder
                    .map_sorted(&[("resume", resume_node), ("tickets", tickets_node)])
            }
            Resume::Refused(why) => {
                let resume_node = self.builder.text("refused");
                let why_text = why.to_string();
                let why_node = self.builder.text(&why_text);
                self.builder.map_sorted(&[("resume", resume_node), ("why", why_node)])
            }
            Resume::Interrupted { why } => {
                let resume_node = self.builder.text("interrupted");
                let why_node = self.builder.text(&why);
                self.builder.map_sorted(&[("resume", resume_node), ("why", why_node)])
            }
        };
        self.builder.finish_into(root, &mut self.in_buf);
    }

    fn invoke_guest(&mut self) -> Result<(), Fault> {
        if self.in_buf.len() > self.limits.max_io_bytes {
            return Err(Fault(format!(
                "step input ({} bytes) exceeds limit",
                self.in_buf.len()
            )));
        }
        let len = i32::try_from(self.in_buf.len())
            .map_err(|_| Fault("step input length overflow".into()))?;
        let ptr = self
            .alloc
            .call(&mut self.store, len)
            .map_err(|err| Fault(format!("wasm cog_alloc trapped: {err}")))?;
        let start = usize::try_from(ptr)
            .map_err(|_| Fault("wasm cog_alloc returned negative pointer".into()))?;
        self.memory
            .write(&mut self.store, start, &self.in_buf)
            .map_err(|err| Fault(format!("wasm memory write failed: {err}")))?;

        let packed = self
            .step
            .call(&mut self.store, (ptr, len))
            .map_err(|err| Fault(format!("wasm cog_step trapped: {err}")))?;
        let out_ptr = ((packed as u64) >> 32) as usize;
        let out_len = ((packed as u64) & 0xffff_ffff) as usize;
        if out_len > self.limits.max_io_bytes {
            return Err(Fault(format!(
                "wasm cog_step output ({out_len} bytes) exceeds limit"
            )));
        }
        self.out_buf.resize(out_len, 0);
        self.memory
            .read(&self.store, out_ptr, &mut self.out_buf)
            .map_err(|err| Fault(format!("wasm memory read failed: {err}")))?;
        Ok(())
    }

    fn decode_tickets(node: DatumRef<'_>) -> Result<Vec<Ticket>, Fault> {
        let Some(iter) = node.iter_list() else {
            return Err(Fault("wasm step ticket list must be a list".into()));
        };
        let mut out = Vec::with_capacity(iter.len());
        for item in iter {
            let n = item
                .as_u64()
                .and_then(|v| u32::try_from(v).ok())
                .ok_or_else(|| Fault("wasm step ticket must be a u32 integer".into()))?;
            out.push(Ticket(n));
        }
        Ok(out)
    }

    fn decode_step(&mut self) -> Result<(Vec<Op>, Then), Fault> {
        // Borrow `out_buf` via a temporary copy-free slice by splitting borrow or taking ownership.
        let bytes = std::mem::take(&mut self.out_buf);
        let res = (|| -> Result<(Vec<Op>, Then), Fault> {
            let view = DatumArenaView::from_bytes(&bytes)
                .map_err(|err| Fault(format!("wasm cog_step returned invalid DatumArena: {err}")))?;
            let root = view.root();

            if let Some(call) = root.get("call") {
                let (ticket, op) = self.issue_op(call)?;
                return Ok((vec![op], Then::Wait { on: vec![ticket] }));
            }
            if let Some(value) = root.get("finished") {
                return Ok((Vec::new(), Then::Finished(value.to_datum())));
            }
            if let Some(reason) = root.get("faulted").and_then(|v| v.as_str()) {
                return Ok((Vec::new(), Then::Faulted(Fault(reason.to_owned()))));
            }

            let mut ops = Vec::new();
            if let Some(ops_iter) = root.get("ops").and_then(|v| v.iter_list()) {
                ops.reserve(ops_iter.len());
                for guest_op in ops_iter {
                    if let Some(call) = guest_op.get("issue") {
                        let (_, op) = self.issue_op(call)?;
                        ops.push(op);
                    } else if let Some(t) = guest_op.get("withdraw").and_then(|v| v.as_u64()) {
                        let ticket = u32::try_from(t)
                            .map_err(|_| Fault("wasm withdraw ticket overflow".into()))?;
                        ops.push(Op::Withdraw { ticket: Ticket(ticket) });
                    } else {
                        return Err(Fault("wasm op must contain `issue` or `withdraw`".into()));
                    }
                }
            }

            let Some(then_node) = root.get("then") else {
                return Err(Fault(
                    "wasm cog_step returned neither `call`, `finished`, `faulted`, nor `then`"
                        .into(),
                ));
            };
            let then = if then_node.as_str() == Some("exhausted") {
                Then::Exhausted
            } else if let Some(wait) = then_node.get("wait") {
                Then::Wait { on: Self::decode_tickets(wait)? }
            } else if let Some(check) = then_node.get("check") {
                Then::Check { on: Self::decode_tickets(check)? }
            } else if let Some(val) = then_node.get("finished") {
                Then::Finished(val.to_datum())
            } else if let Some(reason) = then_node.get("faulted").and_then(|v| v.as_str()) {
                Then::Faulted(Fault(reason.to_owned()))
            } else {
                return Err(Fault("wasm cog_step `then` has unknown shape".into()));
            };
            Ok((ops, then))
        })();
        self.out_buf = bytes;
        res
    }
}

fn failure_parts(failure: &EffectFailure) -> (&'static str, String) {
    match failure {
        EffectFailure::Edge(edge) => (edge.kind(), edge.reason().to_owned()),
        EffectFailure::Refused(refused) => ("refused", refused.to_string()),
        EffectFailure::Withdrawn => ("withdrawn", "it was withdrawn".to_owned()),
        EffectFailure::Revoked(handle) => ("revoked", format!("handle {} was revoked", handle.0)),
    }
}

impl Instance for WasmInstance {
    fn snapshot(&self) -> Option<Vec<u8>> {
        let raw = self.memory.data(&self.store);
        let total_len = raw.len();
        let used_len = raw.iter().rposition(|&b| b != 0).map_or(0, |idx| idx + 1);
        let mut map = BTreeMap::new();
        map.insert("v".to_string(), Datum::Integer(1u64.into()));
        map.insert("next".to_string(), Datum::Integer((self.next.0 as u64).into()));
        map.insert("input".to_string(), self.input.clone());
        map.insert("mem_len".to_string(), Datum::Integer((total_len as u64).into()));
        map.insert("mem_prefix".to_string(), Datum::Bytes(raw[..used_len].to_vec()));
        Some(Datum::Map(map).to_cbor())
    }

    fn run(&mut self, resume: Resume, slice: &Units) -> Step {
        let allowance = match WasmProgram::arm_store_with_limits(&mut self.store, self.metering, &self.limits, slice) {
            Ok(a) => a,
            Err(fault) => {
                return Step {
                    ops: Vec::new(),
                    then: Then::Faulted(fault),
                    spent: Units::default(),
                    reduce: None,
                };
            }
        };

        self.encode_resume_into(resume);
        let outcome = self.invoke_guest().and_then(|()| self.decode_step());

        let spent = match self.metering {
            Metering::Fuel => {
                let remaining = self.store.get_fuel().unwrap_or(0);
                let consumed = allowance.saturating_sub(remaining);
                Units(BTreeMap::from([(WASM_FUEL.to_string(), consumed)]))
            }
            Metering::Epoch => Units::default(),
        };

        match outcome {
            Ok((ops, then)) => Step { ops, then, spent, reduce: None },
            Err(fault) => Step { ops: Vec::new(), then: Then::Faulted(fault), spent, reduce: None },
        }
    }
}

/// Run one ephemeral WebAssembly cog to completion through a real
/// `x0k_runtime::Machine` + `WasmAdapter`, servicing `Command::Perform` with
/// `perform`. Enforces Haliwell capability tables, argument scopes, fuel/epoch
/// budgets, and crash containment identically to durable cogs.
pub fn run_cog_once<F>(
    program: &WasmProgram,
    input: Datum,
    installs: Vec<Install>,
    budget: Budget,
    mut perform: F,
) -> Result<Datum, Fault>
where
    F: FnMut(&Tag, &Datum) -> AttemptResult,
{
    let mut adapter = WasmAdapter;
    let mut machine = Machine::new(vec![adapter.caps()]);
    let (slot, initial) = machine
        .admit(CogSpec {
            adapter: "wasm",
            program: program.digest().to_string(),
            interpreter: Datum::Null,
            input,
            installs,
            budget,
            nonce: "ephemeral".into(),
            contained: true,
            rests_on_input: false,
        })
        .map_err(|err| Fault(format!("machine refused wasm cog admission: {err:?}")))?;

    let mut queue: VecDeque<Command> = initial.into();
    let mut instance: Option<WasmInstance> = None;
    let mut released_end: Option<Ended> = None;
    let mut tick: u64 = 1;

    while let Some(cmd) = queue.pop_front() {
        let now = Now(tick);
        tick = tick.saturating_add(1);
        let next_cmds = match cmd {
            Command::Read { cog, .. } => {
                machine.on(now, Event::Read { cog, rows: Vec::new(), checkpoint: None })
            }
            Command::Close { cog, program: named, input, installs, .. } => {
                let closure = adapter.close(&named, program, &input, &installs);
                machine.on(now, Event::Closed { cog, closure })
            }
            Command::Start { input, table, next, .. } => {
                instance = Some(adapter.start(program, &input, &table, next)?);
                Vec::new()
            }
            Command::Run { cog, resume, slice, .. } => {
                let Some(inst) = instance.as_mut() else {
                    return Err(Fault("machine issued Run before Start".into()));
                };
                let step = inst.run(resume, &slice);
                machine.on(now, Event::Stepped { cog, step })
            }
            Command::Perform { cog, attempt, tag, arg, .. } => {
                let outcome = perform(&tag, &arg);
                machine.on(
                    now,
                    Event::Answered {
                        cog,
                        attempt,
                        outcome,
                        binding: None,
                        recorded: None,
                        typed: None,
                    },
                )
            }
            Command::WaitDurable { cog_id, position } => {
                machine.on(now, Event::Durable { cog_id, upto: position })
            }
            Command::Release { ended, .. } => {
                instance = None;
                if ended.is_some() {
                    released_end = ended;
                }
                Vec::new()
            }
            Command::Append { .. }
            | Command::Keep { .. }
            | Command::Snapshot { .. }
            | Command::Cancel { .. }
            | Command::Destroy { .. } => Vec::new(),
            other => {
                return Err(Fault(format!(
                    "ephemeral wasm cog driver received unsupported machine command: {other:?}"
                )));
            }
        };
        queue.extend(next_cmds);
    }

    let ended = released_end.or_else(|| match machine.status(slot) {
        Some(Status::Ended(end)) => Some(end.clone()),
        _ => None,
    });
    match ended {
        Some(Ended::Value(val)) => Ok(val),
        Some(Ended::Faulted(why)) => Err(Fault(why)),
        Some(Ended::Exhausted(unit)) => {
            Err(Fault(format!("wasm cog exhausted budget `{unit}`")))
        }
        Some(Ended::Closed(why)) => Err(Fault(format!("wasm cog closed: {why}"))),
        None => Err(Fault(format!(
            "wasm cog ended in unexpected status: {:?}",
            machine.status(slot)
        ))),
    }
}

// ============================================================================
// Unified Freeze / Thaw Resolver (`LiveCog`)
// ============================================================================

/// Lightweight `(mtime, byte_len)` change detector for live `.wasm` overrides.
pub type FileStamp = (std::time::SystemTime, u64);

/// Read a file's `(mtime, byte_len)` stamp, returning `None` if absent or non-file.
pub fn file_stamp(path: &Path) -> Option<FileStamp> {
    let meta = std::fs::metadata(path).ok()?;
    if !meta.is_file() {
        return None;
    }
    Some((meta.modified().ok()?, meta.len()))
}

/// Candidate `.wasm` filenames checked for `module` across `override_dirs`
/// (both hyphenated `<module>.wasm` and Rust crate-lib `<module_underscore>.wasm`).
pub fn wasm_candidate_paths(override_dirs: &[PathBuf], module: &str) -> Vec<PathBuf> {
    let lib_name = module.replace('-', "_");
    let mut paths = Vec::with_capacity(override_dirs.len() * 2);
    for dir in override_dirs {
        paths.push(dir.join(format!("{module}.wasm")));
        if lib_name != module {
            paths.push(dir.join(format!("{lib_name}.wasm")));
        }
    }
    paths
}

/// Locate the first existing `.wasm` override for `module` in `override_dirs`.
pub fn find_wasm_override(override_dirs: &[PathBuf], module: &str) -> Option<(PathBuf, FileStamp)> {
    wasm_candidate_paths(override_dirs, module)
        .into_iter()
        .find_map(|p| file_stamp(&p).map(|s| (p, s)))
}

/// Which runtime currently backs a [`LiveCog`].
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub enum CogRuntime {
    Native,
    Wasm,
}

enum ActiveCog {
    Native(NativeProgram),
    Wasm {
        program: WasmProgram,
        path: PathBuf,
        stamp: FileStamp,
    },
}

/// Unified Haliwell freeze/thaw resolver for any UI or domain cog.
///
/// Ships frozen in-process (`NativeProgram` via `NativeAdapter`) and watches
/// `override_dirs` for `<module>.wasm` overrides. When a valid `.wasm` file
/// appears, it thaws live onto `WasmProgram` (warm `Store` + `DatumArena` +
/// configured [`Metering`]); when the file changes, it reloads; when the file
/// is removed, it re-freezes cleanly back to native without losing caller state.
pub struct LiveCog {
    module: String,
    native_fallback: NativeProgram,
    override_dirs: Vec<PathBuf>,
    metering: Metering,
    active: ActiveCog,
}

impl LiveCog {
    /// Construct a `LiveCog` defaulting to `native_fallback` unless a valid
    /// `<module>.wasm` override already exists in `override_dirs`.
    pub fn new(
        module: impl Into<String>,
        native_fallback: NativeProgram,
        override_dirs: Vec<PathBuf>,
        metering: Metering,
    ) -> Self {
        let module = module.into();
        let active = Self::pick_active(&module, &native_fallback, &override_dirs, metering);
        Self {
            module,
            native_fallback,
            override_dirs,
            metering,
            active,
        }
    }

    fn pick_active(
        module: &str,
        native_fallback: &NativeProgram,
        override_dirs: &[PathBuf],
        metering: Metering,
    ) -> ActiveCog {
        if let Some((path, stamp)) = find_wasm_override(override_dirs, module) {
            if let Ok(bytes) = std::fs::read(&path) {
                match WasmProgram::from_bytes_with_metering(&bytes, metering) {
                    Ok(program) => return ActiveCog::Wasm { program, path, stamp },
                    Err(err) => {
                        tracing::warn!(
                            module = %module,
                            path = %path.display(),
                            error = ?err,
                            "live_cog: invalid wasm override; staying frozen native"
                        );
                    }
                }
            }
        }
        ActiveCog::Native(native_fallback.clone())
    }

    /// Re-check `override_dirs` for live thaw, live reload, or live re-freeze.
    /// Returns `true` when the active backing changed.
    pub fn refresh(&mut self) -> bool {
        let candidate = find_wasm_override(&self.override_dirs, &self.module);
        match (&self.active, candidate) {
            (ActiveCog::Wasm { path, stamp, .. }, Some((cand_path, cand_stamp)))
                if *path == cand_path && *stamp == cand_stamp =>
            {
                false
            }
            (ActiveCog::Native(_), None) => false,
            _ => {
                let prev = self.runtime();
                self.active = Self::pick_active(
                    &self.module,
                    &self.native_fallback,
                    &self.override_dirs,
                    self.metering,
                );
                let next = self.runtime();
                tracing::info!(module = %self.module, from = ?prev, to = ?next, "live_cog.transition");
                true
            }
        }
    }

    pub fn runtime(&self) -> CogRuntime {
        match self.active {
            ActiveCog::Native(_) => CogRuntime::Native,
            ActiveCog::Wasm { .. } => CogRuntime::Wasm,
        }
    }

    pub fn is_thawed_wasm(&self) -> bool {
        self.runtime() == CogRuntime::Wasm
    }

    /// Evaluate a pure cog step directly over `DatumArena` buffers (refreshing
    /// for live thaw/re-freeze first).
    ///
    /// When thawed onto a WASM module exporting `cog_reset()`, builds the input
    /// straight into the warm `DatumArenaBuilder` and passes a zero-copy
    /// [`DatumRef<'_>`] over the warm output slab to `read_output`, avoiding
    /// owned `Datum` and `serde_json::Value` round-trips.
    pub fn eval_pure_arena<R>(
        &mut self,
        build_input: impl FnOnce(&mut DatumArenaBuilder) -> NodeId,
        slice: &Units,
        read_output: impl FnOnce(DatumRef<'_>) -> Result<R, Fault>,
    ) -> Result<R, Fault> {
        let _ = self.refresh();
        match &self.active {
            ActiveCog::Native(program) => {
                let mut builder = DatumArenaBuilder::with_capacity(64, 1024);
                let in_root = build_input(&mut builder);
                let in_bytes = builder.finish(in_root);
                let input = Datum::from_arena(&in_bytes)
                    .map_err(|err| Fault(format!("invalid arena input: {err}")))?;
                let out = eval_pure(&mut NativeAdapter, program, &input, slice)?;
                let out_bytes = out.to_arena();
                let view = DatumArenaView::from_bytes(&out_bytes)
                    .map_err(|err| Fault(format!("invalid arena output: {err}")))?;
                read_output(view.root())
            }
            ActiveCog::Wasm { program, .. } => {
                program.eval_pure_arena(build_input, slice, read_output)
            }
        }
    }

    /// Attempt a zero-copy warm-`Store` pure step directly over `DatumArena`
    /// buffers (refreshing for live thaw/re-freeze first). Returns `Ok(None)`
    /// if the active runtime is native, lacks `cog_reset()`, or requested
    /// effects.
    pub fn try_eval_pure_arena<R>(
        &mut self,
        build_input: impl FnOnce(&mut DatumArenaBuilder) -> NodeId,
        slice: &Units,
        read_output: impl FnOnce(DatumRef<'_>) -> Result<R, Fault>,
    ) -> Result<Option<R>, Fault> {
        let _ = self.refresh();
        match &self.active {
            ActiveCog::Native(_) => Ok(None),
            ActiveCog::Wasm { program, .. } => {
                program.try_eval_pure_arena(build_input, slice, read_output)
            }
        }
    }

    /// Whether the currently active runtime is a thawed WASM module exporting
    /// `cog_reset()` (eligible for the warm-`Store` zero-copy arena fast path).
    pub fn has_warm_reset(&self) -> bool {
        matches!(&self.active, ActiveCog::Wasm { program, .. } if program.has_reset())
    }

    /// Evaluate a pure cog step (refreshing for live thaw/re-freeze first).
    /// Uses warm `Store` reuse when thawed onto a module exporting `cog_reset()`.
    pub fn eval_pure(&mut self, input: &Datum, slice: &Units) -> Result<Datum, Fault> {
        let _ = self.refresh();
        match &self.active {
            ActiveCog::Native(program) => eval_pure(&mut NativeAdapter, program, input, slice),
            ActiveCog::Wasm { program, .. } => program.eval_pure(input, slice),
        }
    }

    /// Verify that repeated pure steps across `input_a -> input_b -> input_a`
    /// are byte-identical (and, when thawed onto a warm `Store` with
    /// `cog_reset()`, that linear memory stays bounded).
    pub fn verify_warm_reset_determinism(
        &mut self,
        input_a: &Datum,
        input_b: &Datum,
        slice: &Units,
    ) -> Result<(), Fault> {
        let _ = self.refresh();
        match &self.active {
            ActiveCog::Native(program) => {
                let first = eval_pure(&mut NativeAdapter, program, input_a, slice)?;
                let _ = eval_pure(&mut NativeAdapter, program, input_b, slice)?;
                let second = eval_pure(&mut NativeAdapter, program, input_a, slice)?;
                if first.to_arena() != second.to_arena() {
                    return Err(Fault(
                        "native cog non-determinism across repeated pure steps".into(),
                    ));
                }
                Ok(())
            }
            ActiveCog::Wasm { program, .. } => {
                program.verify_warm_reset_determinism(input_a, input_b, slice)
            }
        }
    }

    /// Run an ephemeral (potentially effectful) cog step through Haliwell,
    /// refreshing for live thaw/re-freeze first. When thawed on a pure cog with
    /// `cog_reset()` and no installs, takes the warm `Store` fast path.
    pub fn run_once<F>(
        &mut self,
        input: Datum,
        installs: Vec<Install>,
        budget: Budget,
        perform: F,
    ) -> Result<Datum, Fault>
    where
        F: FnMut(&Tag, &Datum) -> AttemptResult,
    {
        let _ = self.refresh();
        match &self.active {
            ActiveCog::Native(program) => {
                eval_pure(&mut NativeAdapter, program, &input, &budget.slice)
            }
            ActiveCog::Wasm { program, .. } => {
                if installs.is_empty() && program.has_reset() {
                    program.eval_pure(&input, &budget.slice)
                } else {
                    run_cog_once(program, input, installs, budget, perform)
                }
            }
        }
    }
}

#[cfg(test)]
mod tests;
```

<a name="chunk-tests"></a><sub>[`src/tests.rs`](../../crates/x0k-runtime-wasm/src/tests.rs) · `#tests`</sub>

```rust {#tests file="src/tests.rs"}
use std::collections::BTreeMap;

use x0k_runtime::budget::{Budget, Units};
use x0k_runtime::machine::{CogSpec, Status};
use x0k_runtime::row::{Body, Ended};
use x0k_runtime::sim::{
    clock_install, counter_and_clock, counter_install, crash_everywhere, terminal, Sim, World,
};
use x0k_runtime::{Adapter, Fault};
use x0k_runtime_contract::{Datum, Reference};

use super::*;

fn int(n: u64) -> Datum {
    Datum::Integer(n.into())
}

fn map(pairs: Vec<(&str, Datum)>) -> Datum {
    Datum::Map(pairs.into_iter().map(|(k, v)| (k.to_owned(), v)).collect())
}

fn encode_wat_bytes(bytes: &[u8]) -> String {
    use std::fmt::Write as _;
    let mut out = String::with_capacity(bytes.len() * 3);
    for &b in bytes {
        let _ = write!(out, "\\{b:02x}");
    }
    out
}

/// WAT cog matching `x0k-runtime`'s canonical `counts_twice` conformance
/// program: calls `Counter/next(1)`, then `Clock/now(null)`, then
/// `Counter/next(1)`, and finishes with `3`. Returns pre-encoded `DatumArena`
/// slabs from static linear memory.
fn counts_twice_wat() -> String {
    let call_counter = map(vec![(
        "call",
        map(vec![
            ("interface", Datum::Text("Counter".into())),
            ("op", Datum::Text("next".into())),
            ("arg", int(1)),
        ]),
    )])
    .to_arena();
    let call_clock = map(vec![(
        "call",
        map(vec![
            ("interface", Datum::Text("Clock".into())),
            ("op", Datum::Text("now".into())),
            ("arg", Datum::Null),
        ]),
    )])
    .to_arena();
    let finished_3 = map(vec![("finished", int(3))]).to_arena();

    let off0 = 64usize;
    let off1 = (off0 + call_counter.len() + 16) & !15;
    let off2 = (off1 + call_clock.len() + 16) & !15;

    format!(
        r#"
(module
  (memory (export "memory") 2)
  ;; Address 0: step counter (i32)
  ;; Address 4: bump allocator pointer (starts at 4096)
  (data (i32.const 4) "\00\10\00\00")
  (data (i32.const {off0}) "{d0}")
  (data (i32.const {off1}) "{d1}")
  (data (i32.const {off2}) "{d2}")

  (func (export "cog_alloc") (param $len i32) (result i32)
    (local $ptr i32)
    (local.set $ptr (i32.load (i32.const 4)))
    (i32.store (i32.const 4) (i32.add (local.get $ptr) (local.get $len)))
    (local.get $ptr)
  )

  (func (export "cog_step") (param $ptr i32) (param $len i32) (result i64)
    (local $step i32)
    (local.set $step (i32.load (i32.const 0)))
    (i32.store (i32.const 0) (i32.add (local.get $step) (i32.const 1)))

    (if (i32.eq (local.get $step) (i32.const 0))
      (then
        (return (i64.or (i64.shl (i64.const {off0}) (i64.const 32)) (i64.const {l0})))
      )
    )
    (if (i32.eq (local.get $step) (i32.const 1))
      (then
        (return (i64.or (i64.shl (i64.const {off1}) (i64.const 32)) (i64.const {l1})))
      )
    )
    (if (i32.eq (local.get $step) (i32.const 2))
      (then
        (return (i64.or (i64.shl (i64.const {off0}) (i64.const 32)) (i64.const {l0})))
      )
    )
    (i64.or (i64.shl (i64.const {off2}) (i64.const 32)) (i64.const {l2}))
  )
)
"#,
        d0 = encode_wat_bytes(&call_counter),
        d1 = encode_wat_bytes(&call_clock),
        d2 = encode_wat_bytes(&finished_3),
        l0 = call_counter.len(),
        l1 = call_clock.len(),
        l2 = finished_3.len(),
    )
}

fn wasm_spec(counter_probe: bool) -> CogSpec {
    CogSpec {
        adapter: "wasm",
        program: "counts-twice".into(),
        interpreter: Datum::Null,
        input: Datum::Null,
        installs: vec![counter_install(counter_probe), clock_install()],
        budget: Budget::default(),
        nonce: "alice-wasm-1".into(),
        contained: true,
        rests_on_input: false,
    }
}

fn wasm_sim(world: World) -> Sim<WasmAdapter> {
    let wat = counts_twice_wat();
    let program = WasmProgram::from_bytes(wat.as_bytes()).expect("compile counts_twice WAT");
    Sim::new(
        WasmAdapter,
        BTreeMap::from([("counts-twice".to_string(), program)]),
        world,
    )
}

#[test]
fn wasm_cog_finishes_and_passes_crash_everywhere_with_deterministic_closure_pin() {
    let mut sim = wasm_sim(counter_and_clock());
    let cog = sim.admit(wasm_spec(true));
    sim.run(None);
    let cog_id = sim.machine.cog_id(cog).expect("admitted").clone();
    assert_eq!(terminal(&sim.world.store, &cog_id), Some(Ended::Value(int(3))));
    assert_eq!(sim.machine.status(cog), Some(&Status::Ended(Ended::Value(int(3)))));
    let pin = sim.machine.closure(cog).expect("closure pin").clone();
    let kinds: Vec<&str> = sim
        .world
        .store
        .read(&cog_id)
        .iter()
        .map(|r| r.row.body.kind())
        .collect();
    assert_eq!(
        kinds,
        ["admit", "eff", "eff_result", "eff", "eff_result", "eff", "eff_result", "terminal"]
    );

    // Closure pin invariants: nonce-independent, input-sensitive, binding-order-sensitive.
    let wat = counts_twice_wat();
    let program = WasmProgram::from_bytes(wat.as_bytes()).unwrap();
    let mut adapter = WasmAdapter;
    let same = adapter
        .close("other-name", &program, &Datum::Null, &wasm_spec(true).installs)
        .unwrap();
    assert_eq!(same, pin, "closure pin is content-addressed, not admission-named");
    let diff_input = adapter.close("x", &program, &int(99), &wasm_spec(true).installs).unwrap();
    assert_ne!(diff_input, pin, "different input must yield different closure pin");
    let mut swapped = wasm_spec(true).installs;
    swapped.swap(0, 1);
    let diff_order = adapter.close("x", &program, &Datum::Null, &swapped).unwrap();
    assert_ne!(diff_order, pin, "swapped install bindings must yield different closure pin");

    // Crash at every single command boundary and verify full recovery with zero duplicate effects.
    let make = |world: World| wasm_sim(world);
    let (_, recovered) = crash_everywhere(&make, &counter_and_clock, &wasm_spec(true));
    assert!(!recovered.is_empty(), "crash_everywhere must exercise recovery boundaries");
    for run in &recovered {
        let recovered_id = run.world.store.cog_ids().into_iter().next().expect("cog id");
        assert_eq!(
            terminal(&run.world.store, &recovered_id),
            Some(Ended::Value(int(3))),
            "crash at {:?} failed to recover to 3",
            (run.at, run.crash)
        );
        for recorded in run.world.store.read(&recovered_id) {
            if let Body::EffResult(result) = recorded.row.body {
                assert_eq!(result.closure, pin);
            }
        }
    }
}

#[test]
fn wasm_adapter_rejects_imports_and_contains_traps_fuel_and_epoch_timeouts() {
    let with_import = r#"
    (module
      (import "env" "escape" (func))
      (memory (export "memory") 1)
      (func (export "cog_alloc") (param i32) (result i32) (i32.const 64))
      (func (export "cog_step") (param i32 i32) (result i64) (i64.const 0))
    )"#;
    let err = WasmProgram::from_bytes(with_import.as_bytes()).err().expect("imports must be rejected");
    assert!(err.0.contains("import-free"), "unexpected error: {}", err.0);

    let trap_wat = r#"
    (module
      (memory (export "memory") 1)
      (func (export "cog_alloc") (param i32) (result i32) (i32.const 64))
      (func (export "cog_step") (param i32 i32) (result i64) (unreachable))
    )"#;
    let trap_prog = WasmProgram::from_bytes(trap_wat.as_bytes()).expect("compile trap");
    let mut adapter = WasmAdapter;
    let table = Table::default();
    let mut inst = adapter.start(&trap_prog, &Datum::Null, &table, Ticket(1)).expect("start");
    let step = inst.run(Resume::Begin, &Units::default());
    assert!(matches!(step.then, Then::Faulted(Fault(ref m)) if m.contains("trapped")), "{step:?}");

    let spin_wat = r#"
    (module
      (memory (export "memory") 1)
      (func (export "cog_alloc") (param i32) (result i32) (i32.const 64))
      (func (export "cog_step") (param i32 i32) (result i64)
        (loop $l (br $l))
        (i64.const 0)
      )
    )"#;
    // Fuel metering stops infinite loop deterministically.
    let spin_prog = WasmProgram::from_bytes(spin_wat.as_bytes()).expect("compile spin");
    let mut spin_inst = adapter.start(&spin_prog, &Datum::Null, &table, Ticket(1)).expect("start");
    let limited = Units(BTreeMap::from([(WASM_FUEL.to_string(), 10_000)]));
    let step = spin_inst.run(Resume::Begin, &limited);
    assert!(matches!(step.then, Then::Faulted(_)), "infinite loop must stop on fuel: {step:?}");
    assert!(step.spent.0.get(WASM_FUEL).copied().unwrap_or(0) > 0, "fuel spend must be recorded");

    // Epoch metering stops infinite loop within wall-clock deadline without fuel overhead.
    let epoch_spin = WasmProgram::from_bytes_epoch(spin_wat.as_bytes()).expect("compile epoch spin");
    let epoch_budget = Units(BTreeMap::from([(WASM_EPOCH_MS.to_string(), 30)]));
    let err = epoch_spin
        .eval_pure(&Datum::Null, &epoch_budget)
        .expect_err("infinite loop must stop on epoch deadline");
    assert!(err.0.contains("trapped"), "expected epoch trap, got: {}", err.0);
}

#[test]
fn wasm_cog_exercises_multi_op_issue_withdraw_and_wait() {
    let step0 = map(vec![
        (
            "ops",
            Datum::List(vec![
                map(vec![(
                    "issue",
                    map(vec![
                        ("interface", Datum::Text("Counter".into())),
                        ("op", Datum::Text("next".into())),
                        ("arg", int(1)),
                    ]),
                )]),
                map(vec![(
                    "issue",
                    map(vec![
                        ("interface", Datum::Text("Clock".into())),
                        ("op", Datum::Text("now".into())),
                        ("arg", Datum::Null),
                    ]),
                )]),
                map(vec![("withdraw", int(1))]),
            ]),
        ),
        ("then", map(vec![("wait", Datum::List(vec![int(0)]))])),
    ])
    .to_arena();
    let step1 = map(vec![("finished", Datum::Text("done-multi".into()))]).to_arena();
    let off0 = 64usize;
    let off1 = (off0 + step0.len() + 16) & !15;

    let multi_wat = format!(
        r#"
    (module
      (memory (export "memory") 2)
      (data (i32.const 4) "\00\10\00\00")
      (data (i32.const {off0}) "{d0}")
      (data (i32.const {off1}) "{d1}")

      (func (export "cog_alloc") (param $len i32) (result i32)
        (local $ptr i32)
        (local.set $ptr (i32.load (i32.const 4)))
        (i32.store (i32.const 4) (i32.add (local.get $ptr) (local.get $len)))
        (local.get $ptr)
      )

      (func (export "cog_step") (param $ptr i32) (param $len i32) (result i64)
        (local $step i32)
        (local.set $step (i32.load (i32.const 0)))
        (i32.store (i32.const 0) (i32.add (local.get $step) (i32.const 1)))
        (if (i32.eq (local.get $step) (i32.const 0))
          (then
            (return (i64.or (i64.shl (i64.const {off0}) (i64.const 32)) (i64.const {l0})))
          )
        )
        (i64.or (i64.shl (i64.const {off1}) (i64.const 32)) (i64.const {l1}))
      )
    )"#,
        d0 = encode_wat_bytes(&step0),
        d1 = encode_wat_bytes(&step1),
        l0 = step0.len(),
        l1 = step1.len(),
    );

    let prog = WasmProgram::from_bytes(multi_wat.as_bytes()).expect("compile multi");
    let mut sim = Sim::new(
        WasmAdapter,
        BTreeMap::from([("multi".to_string(), prog)]),
        counter_and_clock(),
    );
    let cog = sim.admit(CogSpec {
        adapter: "wasm",
        program: "multi".into(),
        interpreter: Datum::Null,
        input: Datum::Null,
        installs: vec![counter_install(true), clock_install()],
        budget: Budget::default(),
        nonce: "multi-1".into(),
        contained: true,
        rests_on_input: false,
    });
    sim.run(None);
    let cog_id = sim.machine.cog_id(cog).expect("admitted").clone();
    assert_eq!(
        terminal(&sim.world.store, &cog_id),
        Some(Ended::Value(Datum::Text("done-multi".into())))
    );
}

#[test]
fn warm_pure_store_reuses_linear_memory_and_preserves_full_datum_fidelity() {
    let payload = map(vec![(
        "finished",
        map(vec![
            ("raw_bytes", Datum::Bytes(vec![0, 1, 2, 255])),
            (
                "ref_val",
                Datum::Reference(Reference::Value {
                    identity: "b3:abcd".into(),
                    format: "x0k/blob".into(),
                }),
            ),
            ("cap", Datum::Reference(Reference::Capability(4))),
            ("neg_zero", Datum::Float(-0.0)),
        ]),
    )])
    .to_arena();

    // Pure cog exporting `cog_reset`: resets bump pointer at addr 4 to 4096
    // on every call so 100 consecutive warm invocations stay inside 1 memory page!
    let wat = format!(
        r#"
    (module
      (memory (export "memory") 2)
      (data (i32.const 64) "{data}")
      (func (export "cog_reset")
        (i32.store (i32.const 4) (i32.const 4096))
      )
      (func (export "cog_alloc") (param $len i32) (result i32)
        (local $ptr i32)
        (local.set $ptr (i32.load (i32.const 4)))
        (i32.store (i32.const 4) (i32.add (local.get $ptr) (local.get $len)))
        (local.get $ptr)
      )
      (func (export "cog_step") (param $ptr i32) (param $len i32) (result i64)
        (i64.or (i64.shl (i64.const 64) (i64.const 32)) (i64.const {len}))
      )
    )"#,
        data = encode_wat_bytes(&payload),
        len = payload.len(),
    );

    let prog = WasmProgram::from_bytes_epoch(wat.as_bytes()).expect("compile warm pure cog");
    assert!(prog.has_reset());
    for i in 0..100u64 {
        let out = prog
            .eval_pure(&int(i), &Units::default())
            .expect("warm pure eval succeeds");
        let Datum::Map(m) = out else { panic!("expected map") };
        assert_eq!(m.get("raw_bytes"), Some(&Datum::Bytes(vec![0, 1, 2, 255])));
        assert_eq!(m.get("cap"), Some(&Datum::Reference(Reference::Capability(4))));
        if let Some(Datum::Float(f)) = m.get("neg_zero") {
            assert_eq!(f.to_bits(), (-0.0f64).to_bits());
        } else {
            panic!("expected float");
        }
    }
}

const TRIVIAL_ADD_WAT: &str = r#"(module
  (func (export "add") (param i32 i32) (result i32)
    local.get 0
    local.get 1
    i32.add)
)"#;

fn three_functions_wat(k: i32) -> String {
    format!(
        r#"(module
        (func (export "a") (param i32) (result i32) local.get 0 i32.const 1 i32.add)
        (func (export "b") (param i32) (result i32) local.get 0 i32.const 2 i32.mul)
        (func (export "c") (param i32) (result i32) local.get 0 i32.const {k} i32.sub))"#
    )
}

#[test]
fn pulley64_engine_instantiates_and_runs_under_both_metering_modes() {
    for metering in [Metering::Fuel, Metering::Epoch] {
        let engine = engine_for_target(Some("pulley64"), metering)
            .expect("pulley64 backend compiled into wasmtime");
        let module = Module::new(&engine, TRIVIAL_ADD_WAT).expect("compile to pulley64");
        let mut store: Store<()> = Store::new(&engine, ());
        match metering {
            Metering::Fuel => store.set_fuel(u64::MAX).unwrap(),
            Metering::Epoch => store.set_epoch_deadline(100),
        }
        let instance = WasmtimeInstance::new(&mut store, &module, &[]).expect("instantiate pulley");
        let add = instance
            .get_typed_func::<(i32, i32), i32>(&mut store, "add")
            .expect("resolve add");
        assert_eq!(add.call(&mut store, (2, 3)).expect("run interpreted"), 5);
    }
}

#[test]
fn incremental_function_cache_recompiles_only_changed_function_and_respects_budget() {
    let dir = tempfile::tempdir().unwrap();
    let functions = Arc::new(
        FunctionCache::open(dir.path().join("functions"), FUNCTION_CACHE_BUDGET).unwrap(),
    );
    let engine = engine_with(None, Metering::Epoch, Some(Arc::clone(&functions))).unwrap();
    Module::new(&engine, three_functions_wat(3)).unwrap();
    let hits0 = functions.hits.load(Ordering::Relaxed);
    let inserts0 = functions.inserts.load(Ordering::Relaxed);
    assert!(inserts0 >= 3, "first compile caches all functions: {inserts0}");

    let edited = Module::new(&engine, three_functions_wat(4)).unwrap();
    let hits = functions.hits.load(Ordering::Relaxed) - hits0;
    let inserts = functions.inserts.load(Ordering::Relaxed) - inserts0;
    assert!(inserts > 0 && inserts < inserts0, "incremental cache avoids full recompile: inserts={inserts}, initial={inserts0}");
    assert!(hits >= 2, "unchanged functions hit the cache: {hits}");

    let mut store: Store<()> = Store::new(&engine, ());
    store.set_epoch_deadline(100);
    let instance = WasmtimeInstance::new(&mut store, &edited, &[]).unwrap();
    let c = instance.get_typed_func::<i32, i32>(&mut store, "c").unwrap();
    assert_eq!(c.call(&mut store, 10).unwrap(), 6);

    // Budget enforcement check.
    let budget_dir = tempfile::tempdir().unwrap();
    let bounded = FunctionCache::open(budget_dir.path().to_path_buf(), 10_000).unwrap();
    for k in 0..30u32 {
        assert!(bounded.insert(&k.to_le_bytes(), vec![7; 1000]));
        let held: u64 = std::fs::read_dir(budget_dir.path())
            .unwrap()
            .map(|e| e.unwrap().metadata().unwrap().len())
            .sum();
        assert!(held <= 10_000, "cache exceeded budget: {held}");
    }
}

#[test]
fn identical_bytes_reuse_the_compiled_module() {
    let bytes = wat::parse_str(TRIVIAL_ADD_WAT).unwrap();
    let first = cached_module(&bytes, Metering::Epoch).unwrap();
    let second = cached_module(&bytes, Metering::Epoch).unwrap();
    assert!(Arc::ptr_eq(&first, &second));
}

#[test]
fn live_cog_transitions_native_to_wasm_reloads_and_refreezes() {
    let dir = tempfile::tempdir().unwrap();
    let native = NativeProgram::new("demo-cog", |_input| Ok(Datum::Text("frozen-native".into())));
    let mut cog = LiveCog::new(
        "demo-cog",
        native,
        vec![dir.path().to_path_buf()],
        Metering::Epoch,
    );

    // 1. Starts frozen native.
    assert_eq!(cog.runtime(), CogRuntime::Native);
    assert_eq!(
        cog.eval_pure(&Datum::Null, &Units::default()).unwrap(),
        Datum::Text("frozen-native".into())
    );

    // 2. Drop a warm-Store DatumArena .wasm override -> live thaw.
    let make_wat = |label: &str| {
        let payload = map(vec![("finished", Datum::Text(label.into()))]).to_arena();
        format!(
            r#"(module
              (memory (export "memory") 1)
              (data (i32.const 64) "{data}")
              (func (export "cog_reset"))
              (func (export "cog_alloc") (param i32) (result i32) (i32.const 2048))
              (func (export "cog_step") (param i32 i32) (result i64)
                (i64.or (i64.shl (i64.const 64) (i64.const 32)) (i64.const {len})))
            )"#,
            data = encode_wat_bytes(&payload),
            len = payload.len(),
        )
    };
    let wasm_path = dir.path().join("demo_cog.wasm");
    std::fs::write(&wasm_path, make_wat("thawed-v1").as_bytes()).unwrap();
    assert_eq!(
        cog.eval_pure(&Datum::Null, &Units::default()).unwrap(),
        Datum::Text("thawed-v1".into())
    );
    assert_eq!(cog.runtime(), CogRuntime::Wasm);

    // 3. Overwrite with different length -> live reload.
    std::fs::write(&wasm_path, make_wat("thawed-v2-longer").as_bytes()).unwrap();
    assert_eq!(
        cog.eval_pure(&Datum::Null, &Units::default()).unwrap(),
        Datum::Text("thawed-v2-longer".into())
    );

    // 4. Delete override -> live re-freeze back to native.
    std::fs::remove_file(&wasm_path).unwrap();
    assert_eq!(
        cog.eval_pure(&Datum::Null, &Units::default()).unwrap(),
        Datum::Text("frozen-native".into())
    );
    assert_eq!(cog.runtime(), CogRuntime::Native);
}

#[test]
fn warm_reset_determinism_passes_for_clean_cog_reset() {
    let payload = map(vec![("finished", Datum::Text("stable".into()))]).to_arena();
    let wat = format!(
        r#"(module
          (memory (export "memory") 1)
          (global $bump (mut i32) (i32.const 4096))
          (data (i32.const 64) "{data}")
          (func (export "cog_reset")
            (global.set $bump (i32.const 4096)))
          (func (export "cog_alloc") (param $n i32) (result i32)
            (local $p i32)
            (local.set $p (global.get $bump))
            (global.set $bump (i32.add (local.get $p) (local.get $n)))
            (local.get $p))
          (func (export "cog_step") (param i32 i32) (result i64)
            (i64.or (i64.shl (i64.const 64) (i64.const 32)) (i64.const {len})))
        )"#,
        data = encode_wat_bytes(&payload),
        len = payload.len(),
    );
    let prog = WasmProgram::from_bytes(wat.as_bytes()).expect("clean reset module");
    prog.verify_warm_reset_determinism(
        &Datum::Text("a".into()),
        &Datum::Text("b".into()),
        &Units::default(),
    )
    .expect("clean cog_reset must pass determinism guard");
}

#[test]
fn warm_reset_determinism_catches_leaked_guest_global_state() {
    let first_payload = map(vec![("finished", Datum::Text("step-1".into()))]).to_arena();
    let second_payload = map(vec![("finished", Datum::Text("step-2".into()))]).to_arena();
    // Module leaks `$counter` across `cog_reset` and returns different payloads
    // on odd vs even invocations.
    let wat = format!(
        r#"(module
          (memory (export "memory") 1)
          (global $counter (mut i32) (i32.const 0))
          (data (i32.const 64) "{d1}")
          (data (i32.const 512) "{d2}")
          (func (export "cog_reset"))
          (func (export "cog_alloc") (param i32) (result i32) (i32.const 4096))
          (func (export "cog_step") (param i32 i32) (result i64)
            (global.set $counter (i32.add (global.get $counter) (i32.const 1)))
            (if (result i64) (i32.eq (global.get $counter) (i32.const 1))
              (then (i64.or (i64.shl (i64.const 64) (i64.const 32)) (i64.const {l1})))
              (else (i64.or (i64.shl (i64.const 512) (i64.const 32)) (i64.const {l2})))))
        )"#,
        d1 = encode_wat_bytes(&first_payload),
        l1 = first_payload.len(),
        d2 = encode_wat_bytes(&second_payload),
        l2 = second_payload.len(),
    );
    let prog = WasmProgram::from_bytes(wat.as_bytes()).expect("leaky global module");
    let err = prog
        .verify_warm_reset_determinism(
            &Datum::Text("a".into()),
            &Datum::Text("b".into()),
            &Units::default(),
        )
        .expect_err("leaked global across cog_reset must be caught");
    assert!(
        err.0.contains("non-determinism"),
        "unexpected error message: {}",
        err.0
    );
}

#[test]
fn warm_reset_determinism_catches_unreset_memory_growth() {
    let payload = map(vec![("finished", Datum::Text("ok".into()))]).to_arena();
    // Module grows linear memory by 1 page on every step without rewinding in `cog_reset`.
    let wat = format!(
        r#"(module
          (memory (export "memory") 1)
          (data (i32.const 64) "{data}")
          (func (export "cog_reset"))
          (func (export "cog_alloc") (param i32) (result i32) (i32.const 4096))
          (func (export "cog_step") (param i32 i32) (result i64)
            (drop (memory.grow (i32.const 1)))
            (i64.or (i64.shl (i64.const 64) (i64.const 32)) (i64.const {len})))
        )"#,
        data = encode_wat_bytes(&payload),
        len = payload.len(),
    );
    let prog = WasmProgram::from_bytes(wat.as_bytes()).expect("growing memory module");
    let err = prog
        .verify_warm_reset_determinism(
            &Datum::Text("a".into()),
            &Datum::Text("b".into()),
            &Units::default(),
        )
        .expect_err("unbounded linear memory growth across cog_reset must be caught");
    assert!(
        err.0.contains("memory grew"),
        "unexpected error message: {}",
        err.0
    );
}
```
