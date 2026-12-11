# Standalone Haliwell sidecar host: `x0k-haliwell-host`

```turtle folio:document
implementation:platform\/haliwell-host-bin a x0k:Implementation ;
    x0k:status "draft" ;
    x0k:summary "x0k-haliwell-host: standalone MIT execution-host sidecar binary running WebAssembly extensions over a single bidirectional x0k-operation-session connection (inherited socketpair FD, Unix domain socket, stdio, or in-process duplex), with Cranelift JIT default, Pulley zero-JIT option, pure-RAM ephemeral or compacted durable journal modes, configurable resource limits, and reverse capability delegation with ask_id correlation." ;
    x0k:concerns "haliwell", "sidecar", "wasm", "capabilities", "operation-session", "sandbox" ;
    x0k:motivatedBy architecture:haliwell-public-surface,
        intent:49bf0a79-da0f-8c62-db84-3dd60402933f ;
    folio:tangleCrate "crates/x0k-haliwell-host" ;
    folio:tangleRoot "src/lib.rs" .
```

Any embedding application can spawn `x0k-haliwell-host` inside an OS sandbox
(such as a deny-by-default profile with no network and no credentials) and
drive capability-gated WebAssembly extensions over a single bidirectional
`x0k-operation-session` / `x0k-operation-wire` / `x0k-datum` connection —
keeping the WebAssembly runtime (`wasmtime`) completely out of the parent
process.

## Package manifest and MIT license

Every dependency comes strictly from the MIT `publication:x0k-haliwell`
closure and crates.io, with zero dependency on proprietary spine crates or
PLAN/Gallowglass runtimes.

<a name="chunk-manifest"></a><sub>[`Cargo.toml`](../../crates/x0k-haliwell-host/Cargo.toml) · `#manifest`</sub>

```toml {#manifest file="Cargo.toml"}
[package]
name = "x0k-haliwell-host"
version = "0.1.0"
edition = { workspace = true }
license = "MIT"
description = "Standalone MIT Haliwell WebAssembly execution-host sidecar over bidirectional x0k-operation-session."
repository = "https://github.com/0k-dot-computer/x0k-haliwell"
readme = "../../README.md"
keywords = ["haliwell", "wasm", "wasmtime", "capabilities", "sandbox"]

[[bin]]
name = "x0k-haliwell-host"
path = "src/main.rs"

[dependencies]
blake3 = "1.5"
hex = "0.4.3"
serde = { workspace = true, features = ["derive"] }
sha2 = "0.10"
thiserror = { workspace = true }
tokio = { workspace = true, features = ["io-std", "io-util", "macros", "net", "process", "rt-multi-thread", "signal", "sync", "time"] }
tracing = { workspace = true }
tracing-subscriber = { workspace = true }
x0k-cell-hosting = { path = "../x0k-cell-hosting", default-features = false, features = ["wasm"] , version = "0.1.0" }
x0k-cell-manifest = { path = "../x0k-cell-manifest", version = "0.1.0" }
x0k-datum = { path = "../x0k-datum", version = "0.1.0" }
x0k-operation-session = { path = "../x0k-operation-session", version = "0.2.0" }
x0k-operation-wire = { path = "../x0k-operation-wire", version = "0.1.0" }
x0k-runtime-contract = { path = "../x0k-runtime-contract", version = "0.1.0" }
x0k-runtime-wasm = { path = "../x0k-runtime-wasm", version = "0.1.0" }

[dev-dependencies]
tempfile = "3"
x0k-wasm-guest = { path = "../x0k-wasm-guest", version = "0.1.0" }
```

## Wire protocol (`src/protocol.rs`)

All operations between the parent host and `x0k-haliwell-host` cross one
bidirectional `x0k-operation-session` connection with shapes pinned by
BLAKE3 digests of their canonical `x0k_datum::shape::TypeShape` spellings.

<a name="chunk-protocol"></a><sub>[`src/protocol.rs`](../../crates/x0k-haliwell-host/src/protocol.rs) · `#protocol`</sub>

```rust {#protocol file="src/protocol.rs"}
//! Typed `x0k-datum` wire contract for `x0k-haliwell-host`
//! (`corpora/x0k/implementation/platform/haliwell-host-bin.md`).

use std::collections::BTreeMap;

use serde::{Deserialize, Deserializer, Serialize, Serializer};
use x0k_cell_manifest::{CogMetering, DeclaredOperation, DeclaredService, NeverJournaled, ServiceGrant};
use x0k_datum::shape::{bridge, spell, Shape, TypeShape};
use x0k_datum::Datum;
use x0k_operation_session::session::Shapes;
use x0k_runtime_contract::OperationLimits;
use x0k_runtime_wasm::WasmLimits;

/// Wire protocol version advertised by `host.ping`.
pub const PROTOCOL_VERSION: u64 = 1;

pub const OP_HOST_PING: &str = "host.ping";
pub const OP_HOST_LOAD: &str = "host.load";
pub const OP_HOST_HOT_SWAP: &str = "host.hot_swap";
pub const OP_HOST_UNLOAD: &str = "host.unload";
pub const OP_HOST_LIST: &str = "host.list";
pub const OP_HOST_ASK: &str = "host.ask";
pub const OP_HOST_STATS: &str = "host.stats";
pub const OP_HOST_COMPACT: &str = "host.compact";
pub const OP_HOST_SUBSCRIBE_EVENTS: &str = "host.subscribe_events";
pub const OP_HOST_SHUTDOWN: &str = "host.shutdown";
pub const OP_CAP_INVOKE: &str = "cap.invoke";

/// Byte payload that crosses `x0k-datum` as native `Datum::Bytes` (not an integer list).
#[derive(Clone, Debug, Default, PartialEq, Eq)]
pub struct RawBytes(pub Vec<u8>);

impl Serialize for RawBytes {
    fn serialize<S: Serializer>(&self, serializer: S) -> Result<S::Ok, S::Error> {
        serializer.serialize_bytes(&self.0)
    }
}

impl<'de> Deserialize<'de> for RawBytes {
    fn deserialize<D: Deserializer<'de>>(deserializer: D) -> Result<Self, D::Error> {
        struct BytesVisitor;
        impl<'de> serde::de::Visitor<'de> for BytesVisitor {
            type Value = RawBytes;
            fn expecting(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
                f.write_str("a byte buffer")
            }
            fn visit_bytes<E: serde::de::Error>(self, v: &[u8]) -> Result<Self::Value, E> {
                Ok(RawBytes(v.to_vec()))
            }
            fn visit_byte_buf<E: serde::de::Error>(self, v: Vec<u8>) -> Result<Self::Value, E> {
                Ok(RawBytes(v))
            }
        }
        deserializer.deserialize_byte_buf(BytesVisitor)
    }
}

impl TypeShape for RawBytes {
    fn spelling() -> Datum {
        spell::any()
    }
}

/// Resource limits serialized over `host.ping` and optional `host.load` overrides.
#[derive(Clone, Copy, Debug, PartialEq, Eq, Serialize, Deserialize, Shape)]
pub struct WasmLimitsWire {
    pub max_module_bytes: u64,
    pub max_memory_bytes: u64,
    pub max_io_bytes: u64,
    pub default_step_fuel: u64,
    pub default_step_epoch_ms: u64,
}

impl From<WasmLimits> for WasmLimitsWire {
    fn from(l: WasmLimits) -> Self {
        Self {
            max_module_bytes: l.max_module_bytes as u64,
            max_memory_bytes: l.max_memory_bytes as u64,
            max_io_bytes: l.max_io_bytes as u64,
            default_step_fuel: l.default_step_fuel,
            default_step_epoch_ms: l.default_step_epoch_ms,
        }
    }
}

impl From<WasmLimitsWire> for WasmLimits {
    fn from(w: WasmLimitsWire) -> Self {
        Self {
            max_module_bytes: usize::try_from(w.max_module_bytes).unwrap_or(usize::MAX),
            max_memory_bytes: usize::try_from(w.max_memory_bytes).unwrap_or(usize::MAX),
            max_io_bytes: usize::try_from(w.max_io_bytes).unwrap_or(usize::MAX),
            default_step_fuel: w.default_step_fuel,
            default_step_epoch_ms: w.default_step_epoch_ms,
        }
    }
}

/// One declared operation inside a service grant.
#[derive(Clone, Debug, PartialEq, Eq, Serialize, Deserialize, Shape)]
pub struct OperationDeclWire {
    pub name: String,
    pub side_effect: String,
}

/// Service grant passed on `host.load` / `host.hot_swap`.
#[derive(Clone, Debug, PartialEq, Eq, Serialize, Deserialize, Shape)]
pub struct ServiceGrantWire {
    pub service: String,
    pub tools: Vec<String>,
    pub effect_ceiling: String,
    pub operations: Vec<OperationDeclWire>,
}

impl ServiceGrantWire {
    pub fn into_declared_service(self) -> DeclaredService {
        DeclaredService {
            id: self.service,
            grant: ServiceGrant {
                tools: self.tools,
                effect_ceiling: Some(self.effect_ceiling),
                limits: OperationLimits::default(),
                reads: Vec::new(),
                walks: Vec::new(),
                walker: None,
            },
            operations: self
                .operations
                .into_iter()
                .map(|op| DeclaredOperation {
                    name: op.name,
                    side_effect: op.side_effect,
                })
                .collect(),
        }
    }
}

/// `host.ping` request.
#[derive(Clone, Debug, Default, PartialEq, Eq, Serialize, Deserialize, Shape)]
pub struct PingRequest {}

/// `host.ping` response.
#[derive(Clone, Debug, PartialEq, Eq, Serialize, Deserialize, Shape)]
pub struct PingResponse {
    pub protocol_version: u64,
    pub engine: String,
    pub ephemeral: bool,
    pub limits: WasmLimitsWire,
    pub loaded_count: u64,
}

/// `host.load` / `host.hot_swap` request.
#[derive(Clone, Debug, PartialEq, Eq, Serialize, Deserialize, Shape)]
pub struct LoadRequest {
    pub id: String,
    pub wasm_bytes: Option<RawBytes>,
    pub wasm_path: Option<String>,
    pub sha256: Option<String>,
    /// `"fuel"` (default) or `"epoch"`.
    pub metering: String,
    pub limits: Option<WasmLimitsWire>,
    pub grants: Vec<ServiceGrantWire>,
    /// Map of entry verb -> field names that must be digested and never journaled plaintext.
    pub never_journaled: BTreeMap<String, Vec<String>>,
}

/// Typed protocol validation, codec, and capability-wiring error.
#[derive(Clone, Debug, PartialEq, Eq)]
pub enum ProtocolError {
    UnknownMetering(String),
    Codec(String),
    ServiceWiring(String),
}

impl std::fmt::Display for ProtocolError {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        match self {
            Self::UnknownMetering(other) => {
                write!(f, "unknown metering mode `{other}` (expected `fuel` or `epoch`)")
            }
            Self::Codec(msg) | Self::ServiceWiring(msg) => f.write_str(msg),
        }
    }
}

impl std::error::Error for ProtocolError {}

impl LoadRequest {
    pub fn parse_metering(&self) -> Result<CogMetering, ProtocolError> {
        match self.metering.as_str() {
            "" | "fuel" => Ok(CogMetering::Fuel),
            "epoch" => Ok(CogMetering::Epoch),
            other => Err(ProtocolError::UnknownMetering(other.to_string())),
        }
    }

    pub fn build_never_journaled(&self) -> NeverJournaled {
        NeverJournaled::for_entries(self.never_journaled.clone())
    }
}

/// `host.load` / `host.hot_swap` response.
#[derive(Clone, Debug, PartialEq, Eq, Serialize, Deserialize, Shape)]
pub struct LoadResponse {
    pub id: String,
    pub sha256: String,
    pub generation: u64,
}

/// `host.unload` request.
#[derive(Clone, Debug, PartialEq, Eq, Serialize, Deserialize, Shape)]
pub struct UnloadRequest {
    pub id: String,
}

/// `host.unload` response.
#[derive(Clone, Debug, PartialEq, Eq, Serialize, Deserialize, Shape)]
pub struct UnloadResponse {
    pub unloaded: bool,
}

/// `host.list` request.
#[derive(Clone, Debug, Default, PartialEq, Eq, Serialize, Deserialize, Shape)]
pub struct ListRequest {}

/// One loaded extension summary in `host.list`.
#[derive(Clone, Debug, PartialEq, Eq, Serialize, Deserialize, Shape)]
pub struct ExtensionSummary {
    pub id: String,
    pub sha256: Option<String>,
    pub generation: u64,
    pub services: Vec<String>,
}

/// `host.list` response.
#[derive(Clone, Debug, PartialEq, Eq, Serialize, Deserialize, Shape)]
pub struct ListResponse {
    pub extensions: Vec<ExtensionSummary>,
}

/// `host.ask` request.
#[derive(Clone, Debug, PartialEq, Serialize, Deserialize, Shape)]
pub struct AskRequest {
    pub ask_id: String,
    pub id: String,
    pub verb: String,
    pub args: Datum,
    pub timeout_ms: Option<u64>,
}

/// `host.ask` response.
#[derive(Clone, Debug, PartialEq, Serialize, Deserialize, Shape)]
pub struct AskResponse {
    pub result: Datum,
}

/// `host.stats` request.
#[derive(Clone, Debug, Default, PartialEq, Eq, Serialize, Deserialize, Shape)]
pub struct StatsRequest {}

/// `host.stats` response.
#[derive(Clone, Debug, PartialEq, Eq, Serialize, Deserialize, Shape)]
pub struct StatsResponse {
    pub journal_bytes: u64,
    pub checkpoint_bytes: u64,
    pub in_memory_rows: u64,
    pub loaded_count: u64,
    pub engine: String,
    pub ephemeral: bool,
}

/// `host.compact` request.
#[derive(Clone, Debug, Default, PartialEq, Eq, Serialize, Deserialize, Shape)]
pub struct CompactRequest {}

/// `host.compact` response.
#[derive(Clone, Debug, PartialEq, Eq, Serialize, Deserialize, Shape)]
pub struct CompactResponse {
    pub before_bytes: u64,
    pub after_bytes: u64,
    pub dropped_rows: u64,
    pub kept_rows: u64,
}

/// `host.subscribe_events` request.
#[derive(Clone, Debug, Default, PartialEq, Eq, Serialize, Deserialize, Shape)]
pub struct SubscribeEventsRequest {
    pub ids: Option<Vec<String>>,
}

/// `host.subscribe_events` opening response.
#[derive(Clone, Debug, PartialEq, Eq, Serialize, Deserialize, Shape)]
pub struct SubscribeEventsOpening {
    pub subscribed: bool,
    pub watermark: u64,
}

/// Event pushed over `host.subscribe_events` wakes.
#[derive(Clone, Debug, PartialEq, Eq, Serialize, Deserialize, Shape)]
pub struct HostEvent {
    pub seq: u64,
    /// `"loaded"`, `"swapped"`, `"unloaded"`, or `"trapped"`.
    pub kind: String,
    pub id: String,
    pub detail: Option<String>,
}

/// `host.shutdown` request.
#[derive(Clone, Debug, Default, PartialEq, Eq, Serialize, Deserialize, Shape)]
pub struct ShutdownRequest {}

/// `host.shutdown` response.
#[derive(Clone, Debug, PartialEq, Eq, Serialize, Deserialize, Shape)]
pub struct ShutdownResponse {
    pub ok: bool,
}

/// Reverse `cap.invoke` request from `x0k-haliwell-host` to the parent host.
#[derive(Clone, Debug, PartialEq, Serialize, Deserialize, Shape)]
pub struct CapInvokeRequest {
    pub ask_id: String,
    pub extension_id: String,
    pub service: String,
    pub op: String,
    pub args: Datum,
    pub effect_class: String,
}

/// Reverse `cap.invoke` response from parent host back to `x0k-haliwell-host`.
#[derive(Clone, Debug, PartialEq, Serialize, Deserialize, Shape)]
pub struct CapInvokeResponse {
    pub ok: Option<Datum>,
    pub err_kind: Option<String>,
    pub err_reason: Option<String>,
}

/// Compute a deterministic version-prefixed BLAKE3 fingerprint of a `TypeShape`
/// spelling so any wire protocol version mismatch fails immediately at session open.
fn shape_pin_for_version<T: TypeShape>(version: u64) -> String {
    format!(
        "x0k-haliwell-host/v{version}:b3:{}",
        blake3::hash(&T::spelling().to_cbor()).to_hex()
    )
}

/// The complete pinned `Shapes` table negotiated at session open for wire
/// protocol version `version` across all forward (`host.*`) and reverse (`cap.invoke`) ops.
pub fn protocol_shapes_for_version(version: u64) -> Shapes {
    let entries: Vec<(&'static str, String, String)> = vec![
        (OP_HOST_PING, shape_pin_for_version::<PingRequest>(version), shape_pin_for_version::<PingResponse>(version)),
        (OP_HOST_LOAD, shape_pin_for_version::<LoadRequest>(version), shape_pin_for_version::<LoadResponse>(version)),
        (OP_HOST_HOT_SWAP, shape_pin_for_version::<LoadRequest>(version), shape_pin_for_version::<LoadResponse>(version)),
        (OP_HOST_UNLOAD, shape_pin_for_version::<UnloadRequest>(version), shape_pin_for_version::<UnloadResponse>(version)),
        (OP_HOST_LIST, shape_pin_for_version::<ListRequest>(version), shape_pin_for_version::<ListResponse>(version)),
        (OP_HOST_ASK, shape_pin_for_version::<AskRequest>(version), shape_pin_for_version::<AskResponse>(version)),
        (OP_HOST_STATS, shape_pin_for_version::<StatsRequest>(version), shape_pin_for_version::<StatsResponse>(version)),
        (OP_HOST_COMPACT, shape_pin_for_version::<CompactRequest>(version), shape_pin_for_version::<CompactResponse>(version)),
        (OP_HOST_SUBSCRIBE_EVENTS, shape_pin_for_version::<SubscribeEventsRequest>(version), shape_pin_for_version::<SubscribeEventsOpening>(version)),
        (OP_HOST_SHUTDOWN, shape_pin_for_version::<ShutdownRequest>(version), shape_pin_for_version::<ShutdownResponse>(version)),
        (OP_CAP_INVOKE, shape_pin_for_version::<CapInvokeRequest>(version), shape_pin_for_version::<CapInvokeResponse>(version)),
    ];
    let borrowed: Vec<(&str, &str, &str)> = entries
        .iter()
        .map(|(op, a, r)| (*op, a.as_str(), r.as_str()))
        .collect();
    Shapes::pinned(borrowed)
}

/// The complete pinned `Shapes` table negotiated at session open for [`PROTOCOL_VERSION`].
pub fn protocol_shapes() -> Shapes {
    protocol_shapes_for_version(PROTOCOL_VERSION)
}

/// Encode a typed request or response into canonical `Datum`.
pub fn encode_datum<T: Serialize>(value: &T) -> Result<Datum, ProtocolError> {
    bridge::to_datum(value).map_err(|err| ProtocolError::Codec(format!("datum encode failed: {err}")))
}

/// Decode a typed request or response from canonical `Datum`.
pub fn decode_datum<T: serde::de::DeserializeOwned>(datum: &Datum) -> Result<T, ProtocolError> {
    bridge::from_datum(datum).map_err(|err| ProtocolError::Codec(format!("datum decode failed: {err}")))
}
```

## Pluggable transport layer (`src/transport.rs`)

Because `x0k-operation-session` runs over any `AsyncRead + AsyncWrite + Send + 'static`,
`x0k-haliwell-host` separates the carrier from the protocol and server logic.
Phase 1 provides inherited Unix `socketpair` FD (`--fd`), Unix domain socket
(`--socket`), framed stdin/stdout (`--stdio`, logs strictly on `stderr`), and
in-process `tokio::io::DuplexStream`.

<a name="chunk-transport"></a><sub>[`src/transport.rs`](../../crates/x0k-haliwell-host/src/transport.rs) · `#transport`</sub>

```rust {#transport file="src/transport.rs"}
//! Transport carriers for `x0k-haliwell-host`
//! (`corpora/x0k/implementation/platform/haliwell-host-bin.md`).

use std::io;
use std::path::{Path, PathBuf};
use std::pin::Pin;
use std::task::{Context, Poll};

use tokio::io::{AsyncRead, AsyncWrite, DuplexStream, ReadBuf, Stdin, Stdout};
#[cfg(unix)]
use tokio::net::{UnixListener, UnixStream};

/// Transport selected on the CLI or by an embedding library caller.
#[derive(Clone, Debug, PartialEq, Eq)]
pub enum TransportSpec {
    /// Inherited Unix stream socket file descriptor (e.g. `socketpair(AF_UNIX, SOCK_STREAM)`).
    #[cfg(unix)]
    Fd(i32),
    /// Bind and accept one connection on a Unix domain socket at `path`.
    #[cfg(unix)]
    Socket(PathBuf),
    /// Framed binary operation-session over stdin/stdout (logs strictly on stderr).
    Stdio,
}

/// Combined stdin/stdout `AsyncRead + AsyncWrite` stream.
pub struct StdioStream {
    stdin: Stdin,
    stdout: Stdout,
}

impl StdioStream {
    pub fn new() -> Self {
        Self {
            stdin: tokio::io::stdin(),
            stdout: tokio::io::stdout(),
        }
    }
}

impl Default for StdioStream {
    fn default() -> Self {
        Self::new()
    }
}

impl AsyncRead for StdioStream {
    fn poll_read(
        mut self: Pin<&mut Self>,
        cx: &mut Context<'_>,
        buf: &mut ReadBuf<'_>,
    ) -> Poll<io::Result<()>> {
        Pin::new(&mut self.stdin).poll_read(cx, buf)
    }
}

impl AsyncWrite for StdioStream {
    fn poll_write(
        mut self: Pin<&mut Self>,
        cx: &mut Context<'_>,
        buf: &[u8],
    ) -> Poll<io::Result<usize>> {
        Pin::new(&mut self.stdout).poll_write(cx, buf)
    }

    fn poll_flush(mut self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<io::Result<()>> {
        Pin::new(&mut self.stdout).poll_flush(cx)
    }

    fn poll_shutdown(mut self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<io::Result<()>> {
        Pin::new(&mut self.stdout).poll_shutdown(cx)
    }
}

/// Unified stream carrier handed to `x0k_operation_session::session::serve_bidirectional`.
pub enum HostStream {
    #[cfg(unix)]
    Unix(UnixStream),
    Stdio(StdioStream),
    Duplex(DuplexStream),
}

impl AsyncRead for HostStream {
    fn poll_read(
        self: Pin<&mut Self>,
        cx: &mut Context<'_>,
        buf: &mut ReadBuf<'_>,
    ) -> Poll<io::Result<()>> {
        match self.get_mut() {
            #[cfg(unix)]
            HostStream::Unix(s) => Pin::new(s).poll_read(cx, buf),
            HostStream::Stdio(s) => Pin::new(s).poll_read(cx, buf),
            HostStream::Duplex(s) => Pin::new(s).poll_read(cx, buf),
        }
    }
}

impl AsyncWrite for HostStream {
    fn poll_write(
        self: Pin<&mut Self>,
        cx: &mut Context<'_>,
        buf: &[u8],
    ) -> Poll<io::Result<usize>> {
        match self.get_mut() {
            #[cfg(unix)]
            HostStream::Unix(s) => Pin::new(s).poll_write(cx, buf),
            HostStream::Stdio(s) => Pin::new(s).poll_write(cx, buf),
            HostStream::Duplex(s) => Pin::new(s).poll_write(cx, buf),
        }
    }

    fn poll_flush(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<io::Result<()>> {
        match self.get_mut() {
            #[cfg(unix)]
            HostStream::Unix(s) => Pin::new(s).poll_flush(cx),
            HostStream::Stdio(s) => Pin::new(s).poll_flush(cx),
            HostStream::Duplex(s) => Pin::new(s).poll_flush(cx),
        }
    }

    fn poll_shutdown(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<io::Result<()>> {
        match self.get_mut() {
            #[cfg(unix)]
            HostStream::Unix(s) => Pin::new(s).poll_shutdown(cx),
            HostStream::Stdio(s) => Pin::new(s).poll_shutdown(cx),
            HostStream::Duplex(s) => Pin::new(s).poll_shutdown(cx),
        }
    }
}

/// Adopt an inherited Unix stream socket file descriptor (`--fd <N>`).
#[cfg(unix)]
pub fn open_inherited_fd(fd: i32) -> io::Result<HostStream> {
    use std::os::fd::FromRawFd;
    if fd < 0 {
        return Err(io::Error::new(io::ErrorKind::InvalidInput, "negative file descriptor"));
    }
    // SAFETY: Caller passed an inherited open Unix stream socket FD via `--fd <N>`
    // (such as one end of `socketpair(AF_UNIX, SOCK_STREAM)`). Ownership transfers
    // exclusively to this `UnixStream`, which closes it on drop.
    let std_stream = unsafe { std::os::unix::net::UnixStream::from_raw_fd(fd) };
    std_stream.set_nonblocking(true)?;
    let stream = UnixStream::from_std(std_stream)?;
    Ok(HostStream::Unix(stream))
}

/// Bind a Unix domain socket at `path` (removing any stale socket file) and
/// accept the parent host's connection.
#[cfg(unix)]
pub async fn accept_unix_socket(path: &Path) -> io::Result<HostStream> {
    if let Some(parent) = path.parent().filter(|p| !p.as_os_str().is_empty()) {
        std::fs::create_dir_all(parent)?;
    }
    if path.exists() {
        let _ = std::fs::remove_file(path);
    }
    let listener = UnixListener::bind(path)?;
    #[cfg(unix)]
    {
        use std::os::unix::fs::PermissionsExt;
        let _ = std::fs::set_permissions(path, std::fs::Permissions::from_mode(0o600));
    }
    let (stream, _) = listener.accept().await?;
    Ok(HostStream::Unix(stream))
}

/// Open the transport stream specified by `spec`.
pub async fn open_transport(spec: &TransportSpec) -> io::Result<HostStream> {
    match spec {
        #[cfg(unix)]
        TransportSpec::Fd(fd) => open_inherited_fd(*fd),
        #[cfg(unix)]
        TransportSpec::Socket(path) => accept_unix_socket(path).await,
        TransportSpec::Stdio => Ok(HostStream::Stdio(StdioStream::new())),
    }
}
```

## Sidecar server and parent client (`src/lib.rs`)

The server wraps [`x0k_cell_hosting::embedded::EmbeddedHaliwell`], wires a
reverse `cap.invoke` bridge over the bidirectional `x0k-operation-session`,
and enforces per-extension grants before any reverse call leaves the sandbox.
The parent-side [`HostClient`] pairs with it, validating that every incoming
reverse `cap.invoke` carries an active in-flight `ask_id` matching the
calling `extension_id` before executing the parent's authoritative handler.

<a name="chunk-lib"></a><sub>[`src/lib.rs`](../../crates/x0k-haliwell-host/src/lib.rs) · `#lib`</sub>

```rust {#lib file="src/lib.rs"}
//! Standalone MIT Haliwell sidecar host library (`x0k-haliwell-host`)
//! (`corpora/x0k/implementation/platform/haliwell-host-bin.md`).

pub mod protocol;
pub mod transport;

use std::cell::RefCell;
use std::collections::{BTreeSet, HashMap};
use std::path::PathBuf;
use std::sync::atomic::{AtomicU64, Ordering};
use std::sync::{Arc, Mutex, PoisonError};
use std::time::Duration;

use tokio::sync::{watch, Notify};
use x0k_cell_hosting::embedded::{
    AuthorityContext, AuthorityDenied, AuthorityPolicy, EmbeddedHaliwell, EmbeddedIdentityConfig,
    ExtensionSpec, HaliwellBuilder, HostRefusal, VerbAsk,
};
use x0k_cell_hosting::handler_table::{Handler, Offered, Supplied};
use x0k_datum::Datum;
use x0k_operation_session::session::{
    serve_bidirectional, Answer, Ask, Callee, CallFault, Heard, NotOpened, OpenFault, Opened,
    Session, SessionPolicy, Wake,
};
use x0k_operation_wire::EffectCeiling;
use x0k_runtime_contract::{
    Binding, Declaration, Dispatcher, EdgeFailure, Effect, EffectResult, Failure, OperationId,
};
use x0k_runtime_wasm::{WasmEngineMode, WasmLimits};

use crate::protocol::{
    decode_datum, encode_datum, protocol_shapes, AskRequest, AskResponse, CapInvokeRequest, CapInvokeResponse, ProtocolError,
    CompactResponse, ExtensionSummary, HostEvent, ListResponse, LoadRequest, LoadResponse,
    PingResponse, ShutdownResponse, StatsResponse, SubscribeEventsOpening, SubscribeEventsRequest,
    UnloadRequest, UnloadResponse, OP_CAP_INVOKE, OP_HOST_ASK, OP_HOST_COMPACT, OP_HOST_HOT_SWAP,
    OP_HOST_LIST, OP_HOST_LOAD, OP_HOST_PING, OP_HOST_SHUTDOWN, OP_HOST_STATS,
    OP_HOST_SUBSCRIBE_EVENTS, OP_HOST_UNLOAD, PROTOCOL_VERSION,
};

/// Storage mode for `x0k-haliwell-host`.
#[derive(Clone, Debug, PartialEq, Eq)]
pub enum StorageMode {
    /// Pure in-memory journal & checkpoints (zero disk writes; O(1) RAM via checkpoint pruning).
    Ephemeral,
    /// Persistent `0700` directory with atomic checkpoint-anchored journal compaction.
    DataDir(PathBuf),
}

/// Configuration for running a `x0k-haliwell-host` server instance.
#[derive(Clone, Debug)]
pub struct HostConfig {
    /// Selected WebAssembly execution engine (defaults to Cranelift JIT; Pulley available).
    pub engine: WasmEngineMode,
    /// Ephemeral pure-RAM mode (default) or durable `--data-dir`.
    pub storage: StorageMode,
    /// Host-wide default and ceiling WebAssembly resource limits.
    pub limits: WasmLimits,
    /// Automatic on-disk compaction trigger in bytes for `StorageMode::DataDir` (default 4 MiB).
    pub max_journal_bytes: Option<u64>,
    /// Maximum on-disk budget in bytes for cached program artifacts (default 64 MiB).
    pub data_dir_budget_bytes: Option<u64>,
    /// Operation-session policy (frame cap, in-flight concurrency, subscriptions).
    pub session_policy: SessionPolicy,
}

impl Default for HostConfig {
    fn default() -> Self {
        Self {
            engine: WasmEngineMode::Cranelift,
            storage: StorageMode::Ephemeral,
            limits: WasmLimits::default(),
            max_journal_bytes: Some(4 * 1024 * 1024),
            data_dir_budget_bytes: Some(64 * 1024 * 1024),
            session_policy: SessionPolicy {
                frame_cap: 16 * 1024 * 1024,
                ..SessionPolicy::DEFAULT
            },
        }
    }
}

/// Errors returned while starting or serving `x0k-haliwell-host`.
#[derive(Debug, thiserror::Error)]
pub enum SidecarError {
    #[error("embedded host error: {0}")]
    Host(#[from] HostRefusal),
    #[error("session error: {0}")]
    Session(#[from] OpenFault),
    #[error("I/O error: {0}")]
    Io(#[from] std::io::Error),
}

/// Per-thread call context handed from `BridgeAuthorityPolicy::check` to
/// `RemoteCapDispatcher::handle` on the same synchronous `spawn_blocking` thread.
#[derive(Clone, Debug)]
struct ThreadCapContext {
    extension_id: String,
    ask_id: String,
    effect_class: String,
}

thread_local! {
    static ACTIVE_CAP_CTX: RefCell<Option<ThreadCapContext>> = const { RefCell::new(None) };
}

/// Authority policy installed inside the sidecar that captures the exact
/// `(extension_id, ask_id, effect_class)` on the current worker thread right
/// before `GatewayEdge` dispatches into `RemoteCapDispatcher`.
struct BridgeAuthorityPolicy;

impl AuthorityPolicy for BridgeAuthorityPolicy {
    fn check(&self, ctx: &AuthorityContext) -> Result<(), AuthorityDenied> {
        let ask_id = ctx.caller_principal.clone().unwrap_or_default();
        let captured = ThreadCapContext {
            extension_id: ctx.cell.clone(),
            ask_id,
            effect_class: ctx.declaration.side_effect().as_class_str().to_string(),
        };
        ACTIVE_CAP_CTX.with(|slot| {
            *slot.borrow_mut() = Some(captured);
        });
        Ok(())
    }
}

/// Reverse capability dispatcher forwarding allowed host effects over the
/// bidirectional `x0k-operation-session` to the parent host as `cap.invoke`.
struct RemoteCapDispatcher {
    decl: Declaration,
    session: Arc<Session>,
    runtime: tokio::runtime::Handle,
    seq: Arc<AtomicU64>,
}

impl Dispatcher for RemoteCapDispatcher {
    fn declaration_of(&self, _: &OperationId) -> Option<Declaration> {
        Some(self.decl)
    }

    fn binding_of(&self, _: &OperationId) -> Option<Binding> {
        None
    }

    fn handle(&mut self, effect: Effect<'_>, _: Option<&Binding>) -> Result<EffectResult, Failure> {
        let ctx = ACTIVE_CAP_CTX.with(|slot| slot.borrow_mut().take());
        let Some(ctx) = ctx else {
            return Err(Failure::Edge {
                operation: effect.operation.clone(),
                failure: EdgeFailure::Refused("missing active ask_id context for reverse capability call".into()),
            });
        };
        let call_id = format!("cap-{}", self.seq.fetch_add(1, Ordering::Relaxed));
        let req = CapInvokeRequest {
            ask_id: ctx.ask_id,
            extension_id: ctx.extension_id,
            service: effect.operation.interface().to_string(),
            op: effect.operation.op().to_string(),
            args: effect.argument.clone(),
            effect_class: ctx.effect_class,
        };
        let argument = encode_datum(&req).map_err(|err| Failure::Edge {
            operation: effect.operation.clone(),
            failure: EdgeFailure::Refused(err.to_string()),
        })?;
        let ask = Ask {
            call: call_id,
            operation: OP_CAP_INVOKE.to_string(),
            class: self.decl.side_effect(),
            argument,
            deadline: Some(Duration::from_secs(30)),
            trace: None,
            on_behalf_of: None,
        };
        let session = Arc::clone(&self.session);
        let reply = self.runtime.block_on(async move { session.call(ask).await });
        match reply {
            Ok(datum) => {
                let resp: CapInvokeResponse = decode_datum(&datum).map_err(|err| Failure::Edge {
                    operation: effect.operation.clone(),
                    failure: EdgeFailure::Refused(format!("invalid cap.invoke reply: {err}")),
                })?;
                if let Some(value) = resp.ok {
                    Ok(EffectResult::of(value))
                } else {
                    let reason = resp
                        .err_reason
                        .unwrap_or_else(|| "parent denied capability".to_string());
                    let failure = match resp.err_kind.as_deref() {
                        Some("not_performed") => EdgeFailure::NotPerformed(reason),
                        Some("unknown") => EdgeFailure::Unknown(reason),
                        _ => EdgeFailure::Refused(reason),
                    };
                    Err(Failure::Edge {
                        operation: effect.operation.clone(),
                        failure,
                    })
                }
            }
            Err(CallFault::Refused { why, .. }) => Err(Failure::Edge {
                operation: effect.operation.clone(),
                failure: EdgeFailure::Refused(why),
            }),
            Err(other) => Err(Failure::Edge {
                operation: effect.operation.clone(),
                failure: EdgeFailure::Unknown(format!("reverse cap.invoke transport failed: {other}")),
            }),
        }
    }
}

/// Callee serving `host.*` operations inside `x0k-haliwell-host`.
struct SidecarCallee {
    host: EmbeddedHaliwell,
    session: Arc<Session>,
    runtime: tokio::runtime::Handle,
    cap_seq: Arc<AtomicU64>,
    supplied_services: Mutex<BTreeSet<String>>,
    ephemeral: bool,
    events_tx: watch::Sender<Option<Wake>>,
    event_seq: AtomicU64,
    shutdown_notify: Arc<Notify>,
}

impl SidecarCallee {
    fn emit_event(&self, kind: &str, id: &str, detail: Option<String>) {
        let seq = self.event_seq.fetch_add(1, Ordering::SeqCst) + 1;
        let event = HostEvent {
            seq,
            kind: kind.to_string(),
            id: id.to_string(),
            detail,
        };
        if let Ok(moved) = encode_datum(&event) {
            self.events_tx.send_replace(Some(Wake {
                watermark: Datum::Integer(seq.into()),
                moved,
            }));
        }
    }

    fn ensure_services_supplied(
        &self,
        declared: &[x0k_cell_manifest::DeclaredService],
    ) -> Result<(), ProtocolError> {
        let mut supplied_guard = self
            .supplied_services
            .lock()
            .unwrap_or_else(PoisonError::into_inner);
        for svc in declared {
            if supplied_guard.contains(&svc.id) {
                continue;
            }
            let mut entries: Vec<Offered<'static>> = Vec::new();
            let mut seen_ops = BTreeSet::new();
            for op in &svc.operations {
                seen_ops.insert(op.name.clone());
                let side = EffectCeiling::from_class_str(&op.side_effect)
                    .unwrap_or(EffectCeiling::ReadOnly);
                let decl = if side == EffectCeiling::ReadOnly {
                    Declaration::read()
                } else {
                    Declaration::consequential(side, false).map_err(|e| ProtocolError::ServiceWiring(e.to_string()))?
                };
                let op_id = OperationId::new(&svc.id, &op.name)
                    .map_err(|e| ProtocolError::ServiceWiring(format!("invalid operation `{}/{}`: {e}", svc.id, op.name)))?;
                entries.push(Supplied {
                    operation: op_id,
                    declaration: decl,
                    binding: None,
                    handler: Arc::new(Mutex::new(RemoteCapDispatcher {
                        decl,
                        session: Arc::clone(&self.session),
                        runtime: self.runtime.clone(),
                        seq: Arc::clone(&self.cap_seq),
                    })) as Handler<'static>,
                });
            }
            for tool in &svc.grant.tools {
                let normalized = tool.strip_prefix('/').unwrap_or(tool);
                if let Ok(op_id) = OperationId::parse(normalized) {
                    if op_id.interface() == svc.id && seen_ops.insert(op_id.op().to_string()) {
                        let decl = Declaration::read();
                        entries.push(Supplied {
                            operation: op_id,
                            declaration: decl,
                            binding: None,
                            handler: Arc::new(Mutex::new(RemoteCapDispatcher {
                                decl,
                                session: Arc::clone(&self.session),
                                runtime: self.runtime.clone(),
                                seq: Arc::clone(&self.cap_seq),
                            })) as Handler<'static>,
                        });
                    }
                }
            }
            self.host
                .host_supplied()
                .supply_handled(&svc.id, (), entries)
                .map_err(|e| ProtocolError::ServiceWiring(format!("failed to wire remote service `{}`: {e}", svc.id)))?;
            supplied_guard.insert(svc.id.clone());
        }
        Ok(())
    }

    async fn handle_load(&self, req: LoadRequest, is_hot_swap: bool) -> Answer {
        let metering = match req.parse_metering() {
            Ok(m) => m,
            Err(err) => return Answer::Refused(err.to_string()),
        };
        let wasm_bytes = match (req.wasm_bytes.as_ref(), req.wasm_path.as_ref()) {
            (Some(bytes), _) => bytes.0.clone(),
            (None, Some(path)) => match std::fs::read(path) {
                Ok(bytes) => bytes,
                Err(err) => return Answer::Refused(format!("failed to read wasm_path `{path}`: {err}")),
            },
            (None, None) => {
                return Answer::Refused("host.load requires `wasm_bytes` or `wasm_path`".into())
            }
        };
        let never_journaled = req.build_never_journaled();
        let declared: Vec<_> = req
            .grants
            .into_iter()
            .map(|g| g.into_declared_service())
            .collect();
        if let Err(why) = self.ensure_services_supplied(&declared) {
            return Answer::Refused(why.to_string());
        }
        let spec = ExtensionSpec::new(req.id.clone())
            .with_services(declared)
            .with_never_journaled(never_journaled);
        let limits = req.limits.map(WasmLimits::from);
        let load_res = if is_hot_swap {
            self.host
                .hot_swap_wasm_with_limits(spec, &wasm_bytes, req.sha256.as_deref(), metering, limits)
                .await
        } else {
            self.host
                .load_wasm_with_limits(spec, &wasm_bytes, req.sha256.as_deref(), metering, limits)
                .await
        };
        match load_res {
            Ok(_cog) => {
                let info = self
                    .host
                    .list_extensions()
                    .into_iter()
                    .find(|e| e.name == req.id);
                let sha256 = info
                    .as_ref()
                    .and_then(|i| i.sha256.clone())
                    .unwrap_or_else(|| {
                        use sha2::{Digest, Sha256};
                        hex::encode(Sha256::digest(&wasm_bytes))
                    });
                let generation = info.map_or(1, |i| i.generation);
                self.emit_event(if is_hot_swap { "swapped" } else { "loaded" }, &req.id, Some(sha256.clone()));
                match encode_datum(&LoadResponse {
                    id: req.id,
                    sha256,
                    generation,
                }) {
                    Ok(datum) => Answer::Reply(datum),
                    Err(err) => Answer::Refused(err.to_string()),
                }
            }
            Err(err) => Answer::Refused(format!("{err}")),
        }
    }
}

impl Callee for SidecarCallee {
    async fn call(&self, heard: Heard) -> Answer {
        match heard.operation.as_str() {
            OP_HOST_PING => {
                let resp = PingResponse {
                    protocol_version: PROTOCOL_VERSION,
                    engine: self.host.engine_mode().as_str().to_string(),
                    ephemeral: self.ephemeral,
                    limits: self.host.wasm_limits().into(),
                    loaded_count: self.host.list_extensions().len() as u64,
                };
                match encode_datum(&resp) {
                    Ok(d) => Answer::Reply(d),
                    Err(err) => Answer::Refused(err.to_string()),
                }
            }
            OP_HOST_LOAD => match decode_datum::<LoadRequest>(&heard.argument) {
                Ok(req) => self.handle_load(req, false).await,
                Err(err) => Answer::Refused(err.to_string()),
            },
            OP_HOST_HOT_SWAP => match decode_datum::<LoadRequest>(&heard.argument) {
                Ok(req) => self.handle_load(req, true).await,
                Err(err) => Answer::Refused(err.to_string()),
            },
            OP_HOST_UNLOAD => match decode_datum::<UnloadRequest>(&heard.argument) {
                Ok(req) => match self.host.unload(&req.id).await {
                    Ok(unloaded) => {
                        if unloaded {
                            self.emit_event("unloaded", &req.id, None);
                        }
                        match encode_datum(&UnloadResponse { unloaded }) {
                            Ok(d) => Answer::Reply(d),
                            Err(err) => Answer::Refused(err.to_string()),
                        }
                    }
                    Err(err) => Answer::Refused(format!("{err}")),
                },
                Err(err) => Answer::Refused(err.to_string()),
            },
            OP_HOST_LIST => {
                let extensions = self
                    .host
                    .list_extensions()
                    .into_iter()
                    .map(|e| ExtensionSummary {
                        id: e.name,
                        sha256: e.sha256,
                        generation: e.generation,
                        services: e.services,
                    })
                    .collect();
                match encode_datum(&ListResponse { extensions }) {
                    Ok(d) => Answer::Reply(d),
                    Err(err) => Answer::Refused(err.to_string()),
                }
            }
            OP_HOST_ASK => match decode_datum::<AskRequest>(&heard.argument) {
                Ok(req) => {
                    let timeout = Duration::from_millis(req.timeout_ms.unwrap_or(30_000));
                    let ask = VerbAsk::new(req.id.clone(), req.ask_id.clone(), req.verb, req.args)
                        .with_caller_principal(req.ask_id)
                        .with_timeout(timeout);
                    match self.host.ask(ask).await {
                        Ok(result) => match encode_datum(&AskResponse { result }) {
                            Ok(d) => Answer::Reply(d),
                            Err(err) => Answer::Refused(err.to_string()),
                        },
                        Err(err) => {
                            let reason = format!("{err}");
                            self.emit_event("trapped", &req.id, Some(reason.clone()));
                            Answer::Refused(reason)
                        }
                    }
                }
                Err(err) => Answer::Refused(err.to_string()),
            },
            OP_HOST_STATS => match self.host.journal_stats().await {
                Ok(stats) => {
                    let resp = StatsResponse {
                        journal_bytes: stats.journal_bytes,
                        checkpoint_bytes: stats.checkpoint_bytes,
                        in_memory_rows: stats.in_memory_rows as u64,
                        loaded_count: self.host.list_extensions().len() as u64,
                        engine: self.host.engine_mode().as_str().to_string(),
                        ephemeral: self.ephemeral,
                    };
                    match encode_datum(&resp) {
                        Ok(d) => Answer::Reply(d),
                        Err(err) => Answer::Refused(err.to_string()),
                    }
                }
                Err(err) => Answer::Refused(format!("{err}")),
            },
            OP_HOST_COMPACT => match self.host.compact().await {
                Ok(stats) => {
                    let resp = CompactResponse {
                        before_bytes: stats.before_bytes,
                        after_bytes: stats.after_bytes,
                        dropped_rows: stats.dropped_rows,
                        kept_rows: stats.kept_rows,
                    };
                    match encode_datum(&resp) {
                        Ok(d) => Answer::Reply(d),
                        Err(err) => Answer::Refused(err.to_string()),
                    }
                }
                Err(err) => Answer::Refused(format!("{err}")),
            },
            OP_HOST_SHUTDOWN => {
                self.shutdown_notify.notify_waiters();
                match encode_datum(&ShutdownResponse { ok: true }) {
                    Ok(d) => Answer::Reply(d),
                    Err(err) => Answer::Refused(err.to_string()),
                }
            }
            other => Answer::Refused(format!("unknown host operation `{other}`")),
        }
    }

    async fn subscribe(&self, heard: Heard, _from: Option<Datum>) -> Result<Opened, NotOpened> {
        if heard.operation != OP_HOST_SUBSCRIBE_EVENTS {
            return Err(NotOpened {
                why: format!("operation `{}` does not support subscriptions", heard.operation),
            });
        }
        let _req: SubscribeEventsRequest = decode_datum(&heard.argument).map_err(|err| NotOpened { why: err.to_string() })?;
        let opening = encode_datum(&SubscribeEventsOpening {
            subscribed: true,
            watermark: self.event_seq.load(Ordering::SeqCst),
        })
        .map_err(|err| NotOpened { why: err.to_string() })?;
        Ok(Opened {
            opening,
            wakes: self.events_tx.subscribe(),
        })
    }
}

/// Serve a single bidirectional `x0k-haliwell-host` session over `stream`
/// until the parent disconnects (EOF) or invokes `host.shutdown`.
pub async fn run_host_session<S>(stream: S, config: HostConfig) -> Result<(), SidecarError>
where
    S: tokio::io::AsyncRead + tokio::io::AsyncWrite + Send + 'static,
{
    let ephemeral = matches!(config.storage, StorageMode::Ephemeral);
    let mut builder = match &config.storage {
        StorageMode::Ephemeral => {
            HaliwellBuilder::in_memory().identity(EmbeddedIdentityConfig::EphemeralKey)
        }
        StorageMode::DataDir(dir) => HaliwellBuilder::new(dir)
            .identity(EmbeddedIdentityConfig::InstallKey)
            .max_journal_bytes(config.max_journal_bytes)
            .data_dir_budget_bytes(config.data_dir_budget_bytes),
    };
    builder = builder
        .wasm_limits(config.limits)
        .engine_mode(config.engine)
        .authority_policy(Arc::new(BridgeAuthorityPolicy));

    let host = builder.build().await?;
    let runtime = tokio::runtime::Handle::current();
    let shapes = Arc::new(protocol_shapes());
    let (events_tx, _events_rx) = watch::channel(None);
    let shutdown_notify = Arc::new(Notify::new());
    let shutdown_wait = Arc::clone(&shutdown_notify);

    let host_slot = Arc::new(Mutex::new(Some(host)));
    let host_for_callee = Arc::clone(&host_slot);

    let serve_fut = serve_bidirectional(
        stream,
        config.session_policy,
        shapes,
        None,
        move |session| {
            let host = host_for_callee
                .lock()
                .unwrap_or_else(PoisonError::into_inner)
                .take()
                .expect("EmbeddedHaliwell moved into SidecarCallee once");
            Arc::new(SidecarCallee {
                host,
                session,
                runtime,
                cap_seq: Arc::new(AtomicU64::new(1)),
                supplied_services: Mutex::new(BTreeSet::new()),
                ephemeral,
                events_tx,
                event_seq: AtomicU64::new(0),
                shutdown_notify,
            })
        },
    );

    tokio::select! {
        res = serve_fut => {
            res?;
        }
        _ = shutdown_wait.notified() => {
            // Allow the `host.shutdown` reply frame to flush briefly before exiting.
            tokio::time::sleep(Duration::from_millis(25)).await;
        }
    }
    Ok(())
}

// ============================================================================
// Parent-side typed client & authoritative `cap.invoke` router
// ============================================================================

/// Authoritative parent-side capability handler invoked when `x0k-haliwell-host`
/// forwards a reverse `cap.invoke` for an active in-flight `ask_id`.
pub trait ParentCapHandler: Send + Sync + 'static {
    fn invoke(&self, req: CapInvokeRequest) -> Result<Datum, (String, String)>;
}

/// Parent-side `Callee` validating in-flight `(ask_id, extension_id)` provenance
/// before delegating reverse `cap.invoke` calls to [`ParentCapHandler`].
struct ParentCapCallee<H: ParentCapHandler> {
    handler: Arc<H>,
    in_flight: Arc<Mutex<HashMap<String, String>>>,
}

impl<H: ParentCapHandler> Callee for ParentCapCallee<H> {
    async fn call(&self, heard: Heard) -> Answer {
        if heard.operation != OP_CAP_INVOKE {
            return Answer::Refused(format!("parent does not serve `{}`", heard.operation));
        }
        let req: CapInvokeRequest = match decode_datum(&heard.argument) {
            Ok(r) => r,
            Err(err) => return Answer::Refused(err.to_string()),
        };
        let valid = {
            let guard = self
                .in_flight
                .lock()
                .unwrap_or_else(PoisonError::into_inner);
            guard.get(&req.ask_id).is_some_and(|ext| ext == &req.extension_id)
        };
        if !valid {
            let resp = CapInvokeResponse {
                ok: None,
                err_kind: Some("refused".into()),
                err_reason: Some(format!(
                    "ask_id `{}` is not in flight for extension `{}`",
                    req.ask_id, req.extension_id
                )),
            };
            return match encode_datum(&resp) {
                Ok(d) => Answer::Reply(d),
                Err(err) => Answer::Refused(err.to_string()),
            };
        }
        let resp = match self.handler.invoke(req) {
            Ok(value) => CapInvokeResponse {
                ok: Some(value),
                err_kind: None,
                err_reason: None,
            },
            Err((kind, reason)) => CapInvokeResponse {
                ok: None,
                err_kind: Some(kind),
                err_reason: Some(reason),
            },
        };
        match encode_datum(&resp) {
            Ok(d) => Answer::Reply(d),
            Err(err) => Answer::Refused(err.to_string()),
        }
    }
}

/// Typed client an embedding parent host uses to drive `x0k-haliwell-host`
/// over one bidirectional `x0k-operation-session` stream.
pub struct HostClient {
    session: Session,
    in_flight: Arc<Mutex<HashMap<String, String>>>,
    seq: AtomicU64,
}

impl HostClient {
    /// Open a bidirectional client session over `stream` with authoritative
    /// reverse-capability handler `handler`.
    pub async fn connect<S, H>(
        stream: S,
        handler: Arc<H>,
        policy: SessionPolicy,
    ) -> Result<Self, OpenFault>
    where
        S: tokio::io::AsyncRead + tokio::io::AsyncWrite + Send + 'static,
        H: ParentCapHandler,
    {
        let in_flight = Arc::new(Mutex::new(HashMap::new()));
        let callee = Arc::new(ParentCapCallee {
            handler,
            in_flight: Arc::clone(&in_flight),
        });
        let shapes = protocol_shapes();
        let (session, agreement) =
            Session::open_bidirectional(stream, callee, policy, &shapes, None).await?;
        if !agreement.agrees(OP_HOST_PING) || !agreement.agrees(OP_CAP_INVOKE) {
            let detail = agreement
                .disagreement(OP_HOST_PING)
                .map(|d| format!("protocol version/shape mismatch on host.ping (caller={:?}, callee={:?}): {}", d.caller, d.callee, d.why))
                .unwrap_or_else(|| "session did not agree on required x0k-haliwell-host protocol shapes".into());
            return Err(OpenFault::Unexpected(detail));
        }
        Ok(Self {
            session,
            in_flight,
            seq: AtomicU64::new(1),
        })
    }

    fn next_call_id(&self, prefix: &str) -> String {
        format!("{prefix}-{}", self.seq.fetch_add(1, Ordering::Relaxed))
    }

    /// Manually validate an arbitrary `CapInvokeRequest` against this client's
    /// active in-flight `ask_id` table (useful for security provenance proofs).
    pub fn is_ask_in_flight(&self, ask_id: &str, extension_id: &str) -> bool {
        self.in_flight
            .lock()
            .unwrap_or_else(PoisonError::into_inner)
            .get(ask_id)
            .is_some_and(|ext| ext == extension_id)
    }

    /// Query protocol version, active engine, limits, and loaded extension count.
    pub async fn ping(&self) -> Result<PingResponse, CallFault> {
        let datum = self
            .session
            .call(Ask {
                call: self.next_call_id("ping"),
                operation: OP_HOST_PING.to_string(),
                class: EffectCeiling::ReadOnly,
                argument: encode_datum(&protocol::PingRequest {}).unwrap_or(Datum::Null),
                deadline: Some(Duration::from_secs(10)),
                trace: None,
                on_behalf_of: None,
            })
            .await?;
        decode_datum(&datum).map_err(|err| CallFault::Refused { call: "ping".into(), why: err.to_string() })
    }

    /// Load a WebAssembly extension into the sidecar.
    pub async fn load(&self, req: LoadRequest) -> Result<LoadResponse, CallFault> {
        let arg = encode_datum(&req).map_err(|err| CallFault::Refused { call: "load".into(), why: err.to_string() })?;
        let datum = self
            .session
            .call(Ask {
                call: self.next_call_id("load"),
                operation: OP_HOST_LOAD.to_string(),
                class: EffectCeiling::IdempotentWrite,
                argument: arg,
                deadline: Some(Duration::from_secs(30)),
                trace: None,
                on_behalf_of: None,
            })
            .await?;
        decode_datum(&datum).map_err(|err| CallFault::Refused { call: "load".into(), why: err.to_string() })
    }

    /// Hot-swap an already loaded WebAssembly extension to a new binary/grants.
    pub async fn hot_swap(&self, req: LoadRequest) -> Result<LoadResponse, CallFault> {
        let arg = encode_datum(&req).map_err(|err| CallFault::Refused { call: "hot_swap".into(), why: err.to_string() })?;
        let datum = self
            .session
            .call(Ask {
                call: self.next_call_id("swap"),
                operation: OP_HOST_HOT_SWAP.to_string(),
                class: EffectCeiling::IdempotentWrite,
                argument: arg,
                deadline: Some(Duration::from_secs(30)),
                trace: None,
                on_behalf_of: None,
            })
            .await?;
        decode_datum(&datum).map_err(|err| CallFault::Refused { call: "hot_swap".into(), why: err.to_string() })
    }

    /// Unload a seated extension cleanly.
    pub async fn unload(&self, id: impl Into<String>) -> Result<UnloadResponse, CallFault> {
        let arg = encode_datum(&UnloadRequest { id: id.into() })
            .map_err(|err| CallFault::Refused { call: "unload".into(), why: err.to_string() })?;
        let datum = self
            .session
            .call(Ask {
                call: self.next_call_id("unload"),
                operation: OP_HOST_UNLOAD.to_string(),
                class: EffectCeiling::IdempotentWrite,
                argument: arg,
                deadline: Some(Duration::from_secs(10)),
                trace: None,
                on_behalf_of: None,
            })
            .await?;
        decode_datum(&datum).map_err(|err| CallFault::Refused { call: "unload".into(), why: err.to_string() })
    }

    /// List loaded extensions.
    pub async fn list(&self) -> Result<ListResponse, CallFault> {
        let datum = self
            .session
            .call(Ask {
                call: self.next_call_id("list"),
                operation: OP_HOST_LIST.to_string(),
                class: EffectCeiling::ReadOnly,
                argument: encode_datum(&protocol::ListRequest {}).unwrap_or(Datum::Null),
                deadline: Some(Duration::from_secs(10)),
                trace: None,
                on_behalf_of: None,
            })
            .await?;
        decode_datum(&datum).map_err(|err| CallFault::Refused { call: "list".into(), why: err.to_string() })
    }

    /// Invoke one verb on a loaded extension, registering `ask_id -> extension_id`
    /// in the authoritative in-flight table for the duration of the turn.
    pub async fn ask(&self, req: AskRequest) -> Result<AskResponse, CallFault> {
        let ask_id = req.ask_id.clone();
        let ext_id = req.id.clone();
        let timeout_ms = req.timeout_ms.unwrap_or(30_000);
        {
            self.in_flight
                .lock()
                .unwrap_or_else(PoisonError::into_inner)
                .insert(ask_id.clone(), ext_id);
        }
        let arg = match encode_datum(&req) {
            Ok(a) => a,
            Err(why) => {
                self.in_flight
                    .lock()
                    .unwrap_or_else(PoisonError::into_inner)
                    .remove(&ask_id);
                return Err(CallFault::Refused { call: ask_id, why: why.to_string() });
            }
        };
        let outcome = self
            .session
            .call(Ask {
                call: self.next_call_id("ask"),
                operation: OP_HOST_ASK.to_string(),
                class: EffectCeiling::IdempotentWrite,
                argument: arg,
                deadline: Some(Duration::from_millis(timeout_ms + 5_000)),
                trace: None,
                on_behalf_of: None,
            })
            .await;
        self.in_flight
            .lock()
            .unwrap_or_else(PoisonError::into_inner)
            .remove(&ask_id);
        let datum = outcome?;
        decode_datum(&datum).map_err(|err| CallFault::Refused { call: ask_id, why: err.to_string() })
    }

    /// Fetch storage and runtime footprint metrics.
    pub async fn stats(&self) -> Result<StatsResponse, CallFault> {
        let datum = self
            .session
            .call(Ask {
                call: self.next_call_id("stats"),
                operation: OP_HOST_STATS.to_string(),
                class: EffectCeiling::ReadOnly,
                argument: encode_datum(&protocol::StatsRequest {}).unwrap_or(Datum::Null),
                deadline: Some(Duration::from_secs(10)),
                trace: None,
                on_behalf_of: None,
            })
            .await?;
        decode_datum(&datum).map_err(|err| CallFault::Refused { call: "stats".into(), why: err.to_string() })
    }

    /// Trigger checkpoint-anchored journal compaction.
    pub async fn compact(&self) -> Result<CompactResponse, CallFault> {
        let datum = self
            .session
            .call(Ask {
                call: self.next_call_id("compact"),
                operation: OP_HOST_COMPACT.to_string(),
                class: EffectCeiling::IdempotentWrite,
                argument: encode_datum(&protocol::CompactRequest {}).unwrap_or(Datum::Null),
                deadline: Some(Duration::from_secs(30)),
                trace: None,
                on_behalf_of: None,
            })
            .await?;
        decode_datum(&datum).map_err(|err| CallFault::Refused { call: "compact".into(), why: err.to_string() })
    }

    /// Subscribe to extension lifecycle and trap events.
    pub async fn subscribe_events(
        &self,
        ids: Option<Vec<String>>,
    ) -> Result<(SubscribeEventsOpening, x0k_operation_session::session::Wakes), CallFault> {
        let arg = encode_datum(&SubscribeEventsRequest { ids })
            .map_err(|err| CallFault::Refused { call: "sub".into(), why: err.to_string() })?;
        let (opening_datum, wakes) = self
            .session
            .subscribe(
                Ask {
                    call: self.next_call_id("sub"),
                    operation: OP_HOST_SUBSCRIBE_EVENTS.to_string(),
                    class: EffectCeiling::ReadOnly,
                    argument: arg,
                    deadline: Some(Duration::from_secs(10)),
                    trace: None,
                    on_behalf_of: None,
                },
                None,
            )
            .await?;
        let opening = decode_datum(&opening_datum)
            .map_err(|err| CallFault::Refused { call: "sub".into(), why: err.to_string() })?;
        Ok((opening, wakes))
    }

    /// Request graceful shutdown of the sidecar process.
    pub async fn shutdown(&self) -> Result<ShutdownResponse, CallFault> {
        let datum = self
            .session
            .call(Ask {
                call: self.next_call_id("shutdown"),
                operation: OP_HOST_SHUTDOWN.to_string(),
                class: EffectCeiling::IdempotentWrite,
                argument: encode_datum(&protocol::ShutdownRequest {}).unwrap_or(Datum::Null),
                deadline: Some(Duration::from_secs(5)),
                trace: None,
                on_behalf_of: None,
            })
            .await?;
        decode_datum(&datum).map_err(|err| CallFault::Refused { call: "shutdown".into(), why: err.to_string() })
    }
}
```

## CLI binary entry point (`src/main.rs`)

All diagnostics log strictly to `stderr` so `--stdio` framing on `stdout`
never collides with log output.

<a name="chunk-main"></a><sub>[`src/main.rs`](../../crates/x0k-haliwell-host/src/main.rs) · `#main`</sub>

```rust {#main file="src/main.rs"}
//! `x0k-haliwell-host` standalone sidecar binary
//! (`corpora/x0k/implementation/platform/haliwell-host-bin.md`).

use std::path::PathBuf;
use std::process::ExitCode;

use x0k_haliwell_host::transport::{open_transport, TransportSpec};
use x0k_haliwell_host::{run_host_session, HostConfig, StorageMode};
use x0k_runtime_wasm::WasmEngineMode;

struct CliArgs {
    transport: TransportSpec,
    config: HostConfig,
}

#[derive(Debug)]
enum CliError {
    Usage,
    MissingValue(&'static str),
    InvalidValue { flag: &'static str, value: String },
    UnknownEngine(String),
    UnknownArg(String),
}

impl std::fmt::Display for CliError {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        match self {
            Self::Usage => f.write_str(
                "usage: x0k-haliwell-host [--stdio | --fd <N> | --socket <PATH>] [--engine cranelift|pulley] [--ephemeral | --data-dir <DIR>] [--max-module-bytes N] [--max-memory-bytes N] [--max-io-bytes N] [--default-fuel N] [--default-epoch-ms N] [--max-journal-bytes N] [--data-dir-budget-bytes N]",
            ),
            Self::MissingValue(msg) => f.write_str(msg),
            Self::InvalidValue { flag, value } => write!(f, "invalid {flag} `{value}`"),
            Self::UnknownEngine(other) => {
                write!(f, "unknown --engine `{other}` (expected `cranelift` or `pulley`)")
            }
            Self::UnknownArg(other) => write!(f, "unknown argument `{other}`"),
        }
    }
}

impl std::error::Error for CliError {}

fn parse_host_cli() -> Result<CliArgs, CliError> {
    let mut args = std::env::args().skip(1);
    let mut transport: Option<TransportSpec> = None;
    let mut config = HostConfig::default();

    while let Some(flag) = args.next() {
        match flag.as_str() {
            "--stdio" => transport = Some(TransportSpec::Stdio),
            #[cfg(unix)]
            "--fd" => {
                let raw = args
                    .next()
                    .ok_or(CliError::MissingValue("--fd requires an integer file descriptor"))?;
                let fd: i32 = raw.parse().map_err(|_| CliError::InvalidValue {
                    flag: "--fd",
                    value: raw.clone(),
                })?;
                transport = Some(TransportSpec::Fd(fd));
            }
            #[cfg(unix)]
            "--socket" => {
                let raw = args
                    .next()
                    .ok_or(CliError::MissingValue("--socket requires a path"))?;
                transport = Some(TransportSpec::Socket(PathBuf::from(raw)));
            }
            "--engine" => {
                let raw = args
                    .next()
                    .ok_or(CliError::MissingValue("--engine requires `cranelift` or `pulley`"))?;
                config.engine = match raw.as_str() {
                    "cranelift" => WasmEngineMode::Cranelift,
                    "pulley" => WasmEngineMode::Pulley,
                    other => return Err(CliError::UnknownEngine(other.to_string())),
                };
            }
            "--ephemeral" => config.storage = StorageMode::Ephemeral,
            "--data-dir" => {
                let raw = args
                    .next()
                    .ok_or(CliError::MissingValue("--data-dir requires a directory path"))?;
                config.storage = StorageMode::DataDir(PathBuf::from(raw));
            }
            "--max-module-bytes" => {
                let raw = args
                    .next()
                    .ok_or(CliError::MissingValue("--max-module-bytes requires a byte count"))?;
                config.limits.max_module_bytes = raw.parse().map_err(|_| CliError::InvalidValue {
                    flag: "--max-module-bytes",
                    value: raw.clone(),
                })?;
            }
            "--max-memory-bytes" => {
                let raw = args
                    .next()
                    .ok_or(CliError::MissingValue("--max-memory-bytes requires a byte count"))?;
                config.limits.max_memory_bytes = raw.parse().map_err(|_| CliError::InvalidValue {
                    flag: "--max-memory-bytes",
                    value: raw.clone(),
                })?;
            }
            "--max-io-bytes" => {
                let raw = args
                    .next()
                    .ok_or(CliError::MissingValue("--max-io-bytes requires a byte count"))?;
                config.limits.max_io_bytes = raw.parse().map_err(|_| CliError::InvalidValue {
                    flag: "--max-io-bytes",
                    value: raw.clone(),
                })?;
            }
            "--default-fuel" => {
                let raw = args
                    .next()
                    .ok_or(CliError::MissingValue("--default-fuel requires an integer"))?;
                config.limits.default_step_fuel = raw.parse().map_err(|_| CliError::InvalidValue {
                    flag: "--default-fuel",
                    value: raw.clone(),
                })?;
            }
            "--default-epoch-ms" => {
                let raw = args
                    .next()
                    .ok_or(CliError::MissingValue("--default-epoch-ms requires milliseconds"))?;
                config.limits.default_step_epoch_ms = raw.parse().map_err(|_| CliError::InvalidValue {
                    flag: "--default-epoch-ms",
                    value: raw.clone(),
                })?;
            }
            "--max-journal-bytes" => {
                let raw = args
                    .next()
                    .ok_or(CliError::MissingValue("--max-journal-bytes requires a byte count"))?;
                let bytes: u64 = raw.parse().map_err(|_| CliError::InvalidValue {
                    flag: "--max-journal-bytes",
                    value: raw.clone(),
                })?;
                config.max_journal_bytes = if bytes == 0 { None } else { Some(bytes) };
            }
            "--data-dir-budget-bytes" => {
                let raw = args
                    .next()
                    .ok_or(CliError::MissingValue("--data-dir-budget-bytes requires a byte count"))?;
                let bytes: u64 = raw.parse().map_err(|_| CliError::InvalidValue {
                    flag: "--data-dir-budget-bytes",
                    value: raw.clone(),
                })?;
                config.data_dir_budget_bytes = if bytes == 0 { None } else { Some(bytes) };
            }
            "--help" | "-h" => return Err(CliError::Usage),
            other => return Err(CliError::UnknownArg(other.to_string())),
        }
    }

    let transport = transport.unwrap_or(TransportSpec::Stdio);
    Ok(CliArgs { transport, config })
}

#[tokio::main]
async fn main() -> ExitCode {
    tracing_subscriber::fmt()
        .with_writer(std::io::stderr)
        .with_env_filter(
            tracing_subscriber::EnvFilter::try_from_default_env()
                .unwrap_or_else(|_| tracing_subscriber::EnvFilter::new("warn")),
        )
        .init();

    let cli = match parse_host_cli() {
        Ok(c) => c,
        Err(msg) => {
            eprintln!("{msg}");
            return ExitCode::from(2);
        }
    };

    let stream = match open_transport(&cli.transport).await {
        Ok(s) => s,
        Err(err) => {
            eprintln!("x0k-haliwell-host: failed to open transport: {err}");
            return ExitCode::from(1);
        }
    };

    match run_host_session(stream, cli.config).await {
        Ok(()) => ExitCode::SUCCESS,
        Err(err) => {
            eprintln!("x0k-haliwell-host: session ended with error: {err}");
            ExitCode::from(1)
        }
    }
}
```

## Subprocess integration & security proof suite (`tests/host_process.rs`)

One single integration test binary exercising the real `x0k-haliwell-host`
binary over `--fd` (`socketpair`) and `--stdio`, under both `--engine cranelift`
and `--engine pulley`, verifying full lifecycle, reverse `cap.invoke` with
`ask_id` provenance, sandbox containment, parent EOF exit, O(1) ephemeral
footprint, and `--data-dir` compaction surviving process restart.

<a name="chunk-integration-tests"></a><sub>[`tests/host_process.rs`](../../crates/x0k-haliwell-host/tests/host_process.rs) · `#integration-tests`</sub>

```rust {#integration-tests file="tests/host_process.rs"}
//! Subprocess integration and security proof suite for `x0k-haliwell-host`
//! (`corpora/x0k/implementation/platform/haliwell-host-bin.md`).

use std::collections::BTreeMap;
use std::path::PathBuf;
use std::process::{Child, Command, Stdio};
use std::sync::atomic::{AtomicUsize, Ordering};
use std::sync::{Arc, Mutex, PoisonError};
use std::time::{Duration, Instant};

use sha2::{Digest, Sha256};
use tokio::io::{AsyncRead, AsyncWrite, ReadBuf};
use x0k_datum::Datum;
use x0k_haliwell_host::protocol::{
    decode_datum, AskRequest, CapInvokeRequest, HostEvent, LoadRequest, OperationDeclWire, RawBytes,
    ServiceGrantWire, WasmLimitsWire, PROTOCOL_VERSION,
};
use x0k_haliwell_host::{HostClient, ParentCapHandler};
use x0k_operation_session::session::SessionPolicy;

fn host_binary() -> PathBuf {
    PathBuf::from(env!("CARGO_BIN_EXE_x0k-haliwell-host"))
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
    let status = Command::new("cargo")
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
    let fallback = PathBuf::from("target/wasm32-unknown-unknown/release/examples")
        .join(format!("{name}.wasm"));
    std::fs::read(&fallback).expect("read compiled wasm example from target/")
}

struct ChildStdioStream {
    stdin: tokio::process::ChildStdin,
    stdout: tokio::process::ChildStdout,
}

impl AsyncRead for ChildStdioStream {
    fn poll_read(
        mut self: std::pin::Pin<&mut Self>,
        cx: &mut std::task::Context<'_>,
        buf: &mut ReadBuf<'_>,
    ) -> std::task::Poll<std::io::Result<()>> {
        std::pin::Pin::new(&mut self.stdout).poll_read(cx, buf)
    }
}

impl AsyncWrite for ChildStdioStream {
    fn poll_write(
        mut self: std::pin::Pin<&mut Self>,
        cx: &mut std::task::Context<'_>,
        buf: &[u8],
    ) -> std::task::Poll<std::io::Result<usize>> {
        std::pin::Pin::new(&mut self.stdin).poll_write(cx, buf)
    }

    fn poll_flush(
        mut self: std::pin::Pin<&mut Self>,
        cx: &mut std::task::Context<'_>,
    ) -> std::task::Poll<std::io::Result<()>> {
        std::pin::Pin::new(&mut self.stdin).poll_flush(cx)
    }

    fn poll_shutdown(
        mut self: std::pin::Pin<&mut Self>,
        cx: &mut std::task::Context<'_>,
    ) -> std::task::Poll<std::io::Result<()>> {
        std::pin::Pin::new(&mut self.stdin).poll_shutdown(cx)
    }
}

struct TestParentHandler {
    kv_reads: AtomicUsize,
    admin_calls: AtomicUsize,
    seen_ask_ids: Mutex<Vec<(String, String, String, String)>>,
    allow_admin: std::sync::atomic::AtomicBool,
}

impl TestParentHandler {
    fn new(allow_admin: bool) -> Self {
        Self {
            kv_reads: AtomicUsize::new(0),
            admin_calls: AtomicUsize::new(0),
            seen_ask_ids: Mutex::new(Vec::new()),
            allow_admin: std::sync::atomic::AtomicBool::new(allow_admin),
        }
    }
}

impl ParentCapHandler for TestParentHandler {
    fn invoke(&self, req: CapInvokeRequest) -> Result<Datum, (String, String)> {
        self.seen_ask_ids
            .lock()
            .unwrap_or_else(PoisonError::into_inner)
            .push((req.ask_id.clone(), req.extension_id.clone(), req.service.clone(), req.op.clone()));
        match (req.service.as_str(), req.op.as_str()) {
            ("kv", "get") => {
                self.kv_reads.fetch_add(1, Ordering::SeqCst);
                let text = match req.args {
                    Datum::Text(s) => format!("parent-kv:{s}"),
                    other => format!("parent-kv:{other:?}"),
                };
                Ok(Datum::Text(text))
            }
            ("admin", "deploy") => {
                if !self.allow_admin.load(Ordering::SeqCst) {
                    return Err(("refused".into(), "parent_authority_denied: admin deploy requires approval".into()));
                }
                self.admin_calls.fetch_add(1, Ordering::SeqCst);
                Ok(Datum::Text("deployed-by-parent".into()))
            }
            (svc, op) => Err(("refused".into(), format!("unexpected service {svc}/{op}"))),
        }
    }
}

fn default_grants() -> Vec<ServiceGrantWire> {
    vec![
        ServiceGrantWire {
            service: "kv".into(),
            tools: vec!["/kv/get".into()],
            effect_ceiling: "read_only".into(),
            operations: vec![
                OperationDeclWire { name: "get".into(), side_effect: "read_only".into() },
                OperationDeclWire { name: "set".into(), side_effect: "idempotent_write".into() },
            ],
        },
        ServiceGrantWire {
            service: "admin".into(),
            tools: vec!["/admin/deploy".into()],
            effect_ceiling: "external_effect".into(),
            operations: vec![
                OperationDeclWire { name: "deploy".into(), side_effect: "external_effect".into() },
            ],
        },
    ]
}

fn client_policy() -> SessionPolicy {
    SessionPolicy {
        frame_cap: 16 * 1024 * 1024,
        ..SessionPolicy::DEFAULT
    }
}

#[cfg(unix)]
fn spawn_with_socketpair(extra_args: &[&str]) -> (Child, tokio::net::UnixStream) {
    use std::os::fd::AsRawFd;
    use std::os::unix::net::UnixStream as StdUnixStream;
    use std::os::unix::process::CommandExt;

    let (parent_sock, child_sock) = StdUnixStream::pair().expect("socketpair");
    parent_sock.set_nonblocking(true).expect("nonblocking");
    let child_fd = child_sock.as_raw_fd();

    let mut cmd = Command::new(host_binary());
    cmd.arg("--fd").arg(child_fd.to_string());
    for a in extra_args {
        cmd.arg(a);
    }
    cmd.stdin(Stdio::null())
        .stdout(Stdio::null())
        .stderr(Stdio::piped());

    // Clear FD_CLOEXEC on `child_fd` in the forked child right before exec.
    // SAFETY: `pre_exec` only inspects/clears the `FD_CLOEXEC` flag via async-signal-safe `fcntl`.
    unsafe {
        cmd.pre_exec(move || {
            let flags = fcntl_getfd(child_fd)?;
            if (flags & FD_CLOEXEC) != 0 {
                fcntl_setfd(child_fd, flags & !FD_CLOEXEC)?;
            }
            Ok(())
        });
    }

    let child = cmd.spawn().expect("spawn x0k-haliwell-host over --fd");
    drop(child_sock);
    let stream = tokio::net::UnixStream::from_std(parent_sock).expect("tokio UnixStream");
    (child, stream)
}

#[cfg(unix)]
const FD_CLOEXEC: i32 = 1;
#[cfg(unix)]
const F_GETFD: i32 = 1;
#[cfg(unix)]
const F_SETFD: i32 = 2;

#[cfg(unix)]
extern "C" {
    fn fcntl(fd: i32, cmd: i32, ...) -> i32;
}

#[cfg(unix)]
fn fcntl_getfd(fd: i32) -> std::io::Result<i32> {
    // SAFETY: `fcntl(fd, F_GETFD)` is a standard POSIX query on a valid open FD.
    let res = unsafe { fcntl(fd, F_GETFD) };
    if res < 0 {
        Err(std::io::Error::last_os_error())
    } else {
        Ok(res)
    }
}

#[cfg(unix)]
fn fcntl_setfd(fd: i32, flags: i32) -> std::io::Result<()> {
    // SAFETY: `fcntl(fd, F_SETFD, flags)` is a standard POSIX flag update on a valid open FD.
    let res = unsafe { fcntl(fd, F_SETFD, flags) };
    if res < 0 {
        Err(std::io::Error::last_os_error())
    } else {
        Ok(())
    }
}

async fn run_lifecycle_and_security_suite(engine: &str) {
    let wasm_v1 = load_compiled_wasm_example("echo_extension");
    let wasm_v2 = load_compiled_wasm_example("v2_extension");
    let v1_sha = hex::encode(Sha256::digest(&wasm_v1));

    let (mut child, stream) = spawn_with_socketpair(&[
        "--engine",
        engine,
        "--ephemeral",
        "--max-module-bytes",
        "2097152",
    ]);
    let handler = Arc::new(TestParentHandler::new(false));
    let client = HostClient::connect(stream, Arc::clone(&handler), client_policy())
        .await
        .expect("connect to x0k-haliwell-host");

    // 1. Ping confirms protocol version, engine, ephemeral flag, and custom limit
    let ping = client.ping().await.expect("ping");
    assert_eq!(ping.protocol_version, PROTOCOL_VERSION);
    assert_eq!(ping.engine, engine);
    assert!(ping.ephemeral);
    assert_eq!(ping.limits.max_module_bytes, 2_097_152);
    assert_eq!(ping.loaded_count, 0);

    // 2. Subscribe to lifecycle events before loading
    let (opening, mut wakes) = client.subscribe_events(None).await.expect("subscribe_events");
    assert!(opening.subscribed);

    // 3. Load echo_extension with pinned SHA-256 and grants
    let loaded = client
        .load(LoadRequest {
            id: "ext_a".into(),
            wasm_bytes: Some(RawBytes(wasm_v1.clone())),
            wasm_path: None,
            sha256: Some(v1_sha.clone()),
            metering: "fuel".into(),
            limits: None,
            grants: default_grants(),
            never_journaled: BTreeMap::new(),
        })
        .await
        .expect("load ext_a");
    assert_eq!(loaded.id, "ext_a");
    assert_eq!(loaded.sha256, v1_sha);
    assert_eq!(loaded.generation, 1);

    let wake = tokio::time::timeout(Duration::from_secs(5), wakes.next())
        .await
        .expect("event wake timeout")
        .expect("event wake");
    let ev: HostEvent = decode_datum(&wake.moved).expect("decode HostEvent");
    assert_eq!(ev.kind, "loaded");
    assert_eq!(ev.id, "ext_a");

    // 4. List confirms loaded extension
    let listed = client.list().await.expect("list");
    assert_eq!(listed.extensions.len(), 1);
    assert_eq!(listed.extensions[0].id, "ext_a");

    // 5. Pure ask succeeds
    let ans = client
        .ask(AskRequest {
            ask_id: "ask-ping-1".into(),
            id: "ext_a".into(),
            verb: "ping".into(),
            args: Datum::Text("hello".into()),
            timeout_ms: Some(5_000),
        })
        .await
        .expect("ask ping");
    let Datum::Map(fields) = &ans.result else {
        panic!("expected map reply, got {:?}", ans.result);
    };
    assert_eq!(fields.get("version"), Some(&Datum::Text("v1".into())));

    // 6. Reverse cap.invoke succeeds with exact ask_id correlation
    let kv_ans = client
        .ask(AskRequest {
            ask_id: "ask-kv-42".into(),
            id: "ext_a".into(),
            verb: "read_kv".into(),
            args: Datum::Text("alpha".into()),
            timeout_ms: Some(5_000),
        })
        .await
        .expect("ask read_kv");
    assert_eq!(kv_ans.result, Datum::Text("parent-kv:alpha".into()));
    assert_eq!(handler.kv_reads.load(Ordering::SeqCst), 1);
    assert!(!client.is_ask_in_flight("ask-kv-42", "ext_a"), "ask_id must be cleared after turn");
    let seen = handler.seen_ask_ids.lock().unwrap().clone();
    assert!(seen.contains(&("ask-kv-42".into(), "ext_a".into(), "kv".into(), "get".into())));

    // 7. Parent authority refusal propagates cleanly
    let denied = client
        .ask(AskRequest {
            ask_id: "ask-admin-deny".into(),
            id: "ext_a".into(),
            verb: "call_privileged".into(),
            args: Datum::Text("v1".into()),
            timeout_ms: Some(5_000),
        })
        .await
        .expect("extension returns error reply");
    assert!(
        format!("{:?}", denied.result).contains("parent_authority_denied"),
        "expected parent refusal, got {:?}",
        denied.result
    );
    assert_eq!(handler.admin_calls.load(Ordering::SeqCst), 0);

    // 8. Undeclared service is denied locally BEFORE hitting parent wire
    let seen_before = handler.seen_ask_ids.lock().unwrap().len();
    let undeclared = client
        .ask(AskRequest {
            ask_id: "ask-undeclared".into(),
            id: "ext_a".into(),
            verb: "call_undeclared".into(),
            args: Datum::Null,
            timeout_ms: Some(5_000),
        })
        .await;
    assert!(undeclared.is_err(), "undeclared service must trap/refuse");
    assert_eq!(
        handler.seen_ask_ids.lock().unwrap().len(),
        seen_before,
        "undeclared service must never cross the wire to parent"
    );

    // 9. Security rejection proofs: bad SHA-256, WASI imports, oversized module
    let bad_sha = client
        .load(LoadRequest {
            id: "bad_sha".into(),
            wasm_bytes: Some(RawBytes(wasm_v1.clone())),
            wasm_path: None,
            sha256: Some("0000000000000000000000000000000000000000000000000000000000000000".into()),
            metering: "fuel".into(),
            limits: None,
            grants: Vec::new(),
            never_journaled: BTreeMap::new(),
        })
        .await;
    assert!(bad_sha.is_err(), "SHA-256 mismatch must be refused");

    let oversized = client
        .load(LoadRequest {
            id: "too_big".into(),
            wasm_bytes: Some(RawBytes(vec![0u8; 3 * 1024 * 1024])),
            wasm_path: None,
            sha256: None,
            metering: "fuel".into(),
            limits: None,
            grants: Vec::new(),
            never_journaled: BTreeMap::new(),
        })
        .await;
    assert!(oversized.is_err(), "module exceeding --max-module-bytes must be refused");

    let wasi_import_wasm: &[u8] = &[
        0x00, 0x61, 0x73, 0x6d, 0x01, 0x00, 0x00, 0x00,
        0x01, 0x04, 0x01, 0x60, 0x00, 0x00,
        0x02, 0x23, 0x01,
        0x16, b'w', b'a', b's', b'i', b'_', b's', b'n', b'a', b'p', b's', b'h', b'o', b't', b'_',
        b'p', b'r', b'e', b'v', b'i', b'e', b'w', b'1',
        0x08, b'f', b'd', b'_', b'w', b'r', b'i', b't', b'e',
        0x00, 0x00,
    ];
    let wasi_res = client
        .load(LoadRequest {
            id: "wasi_guest".into(),
            wasm_bytes: Some(RawBytes(wasi_import_wasm.to_vec())),
            wasm_path: None,
            sha256: None,
            metering: "fuel".into(),
            limits: None,
            grants: Vec::new(),
            never_journaled: BTreeMap::new(),
        })
        .await;
    assert!(wasi_res.is_err(), "WASI-importing module must be refused");

    assert!(
        client
            .ask(AskRequest {
                ask_id: "oom-1".into(),
                id: "ext_a".into(),
                verb: "oom".into(),
                args: Datum::Null,
                timeout_ms: Some(5_000),
            })
            .await
            .is_err(),
        "OOM allocation must trap without crashing sidecar"
    );

    // 10. Infinite loop under fuel + epoch and OOM trap WITHOUT crashing sidecar
    client
        .load(LoadRequest {
            id: "rogue_fuel".into(),
            wasm_bytes: Some(RawBytes(wasm_v1.clone())),
            wasm_path: None,
            sha256: None,
            metering: "fuel".into(),
            limits: Some(WasmLimitsWire {
                max_module_bytes: 2 * 1024 * 1024,
                max_memory_bytes: 16 * 1024 * 1024,
                max_io_bytes: 1024 * 1024,
                default_step_fuel: 1_000_000,
                default_step_epoch_ms: 100,
            }),
            grants: Vec::new(),
            never_journaled: BTreeMap::new(),
        })
        .await
        .expect("load rogue_fuel");
    assert!(
        client
            .ask(AskRequest {
                ask_id: "spin-1".into(),
                id: "rogue_fuel".into(),
                verb: "spin".into(),
                args: Datum::Null,
                timeout_ms: Some(5_000),
            })
            .await
            .is_err(),
        "fuel spin must trap"
    );

    client
        .load(LoadRequest {
            id: "rogue_epoch".into(),
            wasm_bytes: Some(RawBytes(wasm_v1.clone())),
            wasm_path: None,
            sha256: None,
            metering: "epoch".into(),
            limits: Some(WasmLimitsWire {
                max_module_bytes: 2 * 1024 * 1024,
                max_memory_bytes: 16 * 1024 * 1024,
                max_io_bytes: 1024 * 1024,
                default_step_fuel: 1_000_000,
                default_step_epoch_ms: 80,
            }),
            grants: Vec::new(),
            never_journaled: BTreeMap::new(),
        })
        .await
        .expect("load rogue_epoch");
    assert!(
        client
            .ask(AskRequest {
                ask_id: "spin-2".into(),
                id: "rogue_epoch".into(),
                verb: "spin".into(),
                args: Datum::Null,
                timeout_ms: Some(5_000),
            })
            .await
            .is_err(),
        "epoch spin must trap"
    );

    // 11. Hot-swap ext_a -> v2_extension works seamlessly after rogue traps
    let swapped = client
        .hot_swap(LoadRequest {
            id: "ext_a".into(),
            wasm_bytes: Some(RawBytes(wasm_v2)),
            wasm_path: None,
            sha256: None,
            metering: "fuel".into(),
            limits: None,
            grants: default_grants(),
            never_journaled: BTreeMap::new(),
        })
        .await
        .expect("hot_swap ext_a");
    assert_eq!(swapped.generation, 2);

    let v2_ans = client
        .ask(AskRequest {
            ask_id: "ask-v2".into(),
            id: "ext_a".into(),
            verb: "ping".into(),
            args: Datum::Text("after-swap".into()),
            timeout_ms: Some(5_000),
        })
        .await
        .expect("ask v2");
    let Datum::Map(v2_fields) = &v2_ans.result else {
        panic!("expected map reply");
    };
    assert_eq!(v2_fields.get("version"), Some(&Datum::Text("v2".into())));

    // 12. Unload + clean shutdown
    let unloaded = client.unload("ext_a").await.expect("unload");
    assert!(unloaded.unloaded);
    let shut = client.shutdown().await.expect("shutdown");
    assert!(shut.ok);
    drop(client);

    let status = child.wait().expect("wait child exit");
    assert!(status.success(), "sidecar exited non-zero: {status:?}");
}

#[cfg(unix)]
#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn sidecar_lifecycle_and_security_under_cranelift_and_pulley() {
    run_lifecycle_and_security_suite("cranelift").await;
    run_lifecycle_and_security_suite("pulley").await;
}

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn stdio_transport_and_parent_eof_clean_exit() {
    let mut child = tokio::process::Command::new(host_binary())
        .args(["--stdio", "--ephemeral", "--engine", "cranelift"])
        .stdin(Stdio::piped())
        .stdout(Stdio::piped())
        .stderr(Stdio::piped())
        .spawn()
        .expect("spawn over --stdio");

    let stream = ChildStdioStream {
        stdin: child.stdin.take().expect("stdin"),
        stdout: child.stdout.take().expect("stdout"),
    };
    let handler = Arc::new(TestParentHandler::new(true));
    let client = HostClient::connect(stream, handler, client_policy())
        .await
        .expect("connect over --stdio");
    let ping = client.ping().await.expect("stdio ping");
    assert_eq!(ping.protocol_version, PROTOCOL_VERSION);
    assert_eq!(ping.engine, "cranelift");

    // Closing the parent stream (EOF) must cause the sidecar to exit cleanly within 1s.
    let t0 = Instant::now();
    drop(client);
    let status = tokio::time::timeout(Duration::from_secs(2), child.wait())
        .await
        .expect("sidecar did not exit promptly on parent EOF")
        .expect("wait child");
    assert!(status.success(), "expected clean exit on EOF, got {status:?}");
    assert!(t0.elapsed() < Duration::from_secs(2), "slow EOF exit: {:?}", t0.elapsed());
}

#[cfg(unix)]
#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn ephemeral_bounded_memory_and_durable_compaction_across_restart() {
    let wasm_v1 = load_compiled_wasm_example("echo_extension");

    // A. Ephemeral mode: 400 calls stay bounded O(1) in RAM with 0 disk bytes.
    {
        let (mut child, stream) = spawn_with_socketpair(&["--ephemeral", "--engine", "cranelift"]);
        let handler = Arc::new(TestParentHandler::new(false));
        let client = HostClient::connect(stream, handler, client_policy())
            .await
            .expect("connect ephemeral");
        client
            .load(LoadRequest {
                id: "mem_ext".into(),
                wasm_bytes: Some(RawBytes(wasm_v1.clone())),
                wasm_path: None,
                sha256: None,
                metering: "fuel".into(),
                limits: None,
                grants: Vec::new(),
                never_journaled: BTreeMap::new(),
            })
            .await
            .expect("load mem_ext");
        for i in 0u64..400 {
            let _ = client
                .ask(AskRequest {
                    ask_id: format!("m-{i}"),
                    id: "mem_ext".into(),
                    verb: "ping".into(),
                    args: Datum::Integer(i.into()),
                    timeout_ms: Some(5_000),
                })
                .await
                .expect("ephemeral ping");
        }
        let stats = client.stats().await.expect("ephemeral stats");
        assert!(stats.ephemeral);
        assert_eq!(stats.journal_bytes, 0, "ephemeral mode must write 0 journal bytes");
        assert_eq!(stats.checkpoint_bytes, 0, "ephemeral mode must write 0 checkpoint bytes");
        assert!(
            stats.in_memory_rows < 256,
            "ephemeral in_memory_rows must stay O(1) bounded by checkpoint pruning, got {}",
            stats.in_memory_rows
        );
        let _ = client.shutdown().await;
        drop(client);
        assert!(child.wait().expect("wait ephemeral").success());
    }

    // B. Durable --data-dir mode: 120 calls -> host.compact shrinks journal_bytes ->
    //    restart fresh sidecar -> state (`calls == 120`) survives across restart!
    let dir = tempfile::tempdir().expect("tempdir");
    let data_dir_str = dir.path().to_str().expect("utf8 path").to_string();
    {
        let (mut child, stream) = spawn_with_socketpair(&[
            "--data-dir",
            &data_dir_str,
            "--max-journal-bytes",
            "0", // disable auto-compact so we test explicit host.compact deterministically
            "--engine",
            "cranelift",
        ]);
        let handler = Arc::new(TestParentHandler::new(false));
        let client = HostClient::connect(stream, handler, client_policy())
            .await
            .expect("connect durable 1");
        client
            .load(LoadRequest {
                id: "dur_ext".into(),
                wasm_bytes: Some(RawBytes(wasm_v1.clone())),
                wasm_path: None,
                sha256: None,
                metering: "fuel".into(),
                limits: None,
                grants: Vec::new(),
                never_journaled: BTreeMap::new(),
            })
            .await
            .expect("load dur_ext");
        for i in 0u64..120 {
            let _ = client
                .ask(AskRequest {
                    ask_id: format!("d-{i}"),
                    id: "dur_ext".into(),
                    verb: "ping".into(),
                    args: Datum::Integer(i.into()),
                    timeout_ms: Some(5_000),
                })
                .await
                .expect("durable ping");
        }
        let before = client.stats().await.expect("stats before compact");
        assert!(!before.ephemeral);
        assert!(before.journal_bytes > 0);
        assert!(before.checkpoint_bytes > 0, "WASM cog must have persisted a checkpoint");

        let compacted = client.compact().await.expect("host.compact");
        assert!(
            compacted.after_bytes < compacted.before_bytes,
            "host.compact must shrink journal_bytes: {compacted:?}"
        );
        let after = client.stats().await.expect("stats after compact");
        assert_eq!(after.journal_bytes, compacted.after_bytes);

        let _ = client.shutdown().await;
        drop(client);
        assert!(child.wait().expect("wait durable 1").success());
    }

    // Respawn a brand new sidecar over the compacted --data-dir and verify state continuity.
    {
        let (mut child, stream) = spawn_with_socketpair(&[
            "--data-dir",
            &data_dir_str,
            "--engine",
            "cranelift",
        ]);
        let handler = Arc::new(TestParentHandler::new(false));
        let client = HostClient::connect(stream, handler, client_policy())
            .await
            .expect("connect durable 2");
        client
            .load(LoadRequest {
                id: "dur_ext".into(),
                wasm_bytes: Some(RawBytes(wasm_v1)),
                wasm_path: None,
                sha256: None,
                metering: "fuel".into(),
                limits: None,
                grants: Vec::new(),
                never_journaled: BTreeMap::new(),
            })
            .await
            .expect("re-seat dur_ext after restart");
        let reply = client
            .ask(AskRequest {
                ask_id: "d-after-restart".into(),
                id: "dur_ext".into(),
                verb: "ping".into(),
                args: Datum::Text("restarted".into()),
                timeout_ms: Some(5_000),
            })
            .await
            .expect("ask after restart");
        let Datum::Map(fields) = &reply.result else {
            panic!("expected map reply after restart, got {:?}", reply.result);
        };
        assert_eq!(
            fields.get("calls"),
            Some(&Datum::Integer(121u64.into())),
            "WASM extension state (`calls`) must survive compaction and process restart"
        );
        let _ = client.shutdown().await;
        drop(client);
        assert!(child.wait().expect("wait durable 2").success());
    }
}


#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn forged_or_stale_ask_id_is_rejected_by_parent_router() {
    use x0k_haliwell_host::protocol::{decode_datum, encode_datum, protocol_shapes, CapInvokeResponse, OP_CAP_INVOKE};
    use x0k_operation_session::session::{serve_bidirectional, Ask, Callee, Heard, Answer};
    use x0k_operation_wire::EffectCeiling;

    let (parent_io, rogue_sidecar_io) = tokio::io::duplex(64 * 1024);
    let handler = Arc::new(TestParentHandler::new(true));
    let handler_check = Arc::clone(&handler);

    // Spawn a rogue sidecar that sends a forged `cap.invoke` with an unissued `ask_id`.
    let rogue = tokio::spawn(async move {
        struct NoopCallee;
        impl Callee for NoopCallee {
            async fn call(&self, _heard: Heard) -> Answer {
                Answer::Refused("noop".into())
            }
        }
        let shapes = Arc::new(protocol_shapes());
        let (done_tx, done_rx) = tokio::sync::oneshot::channel::<CapInvokeResponse>();
        let done_tx = Arc::new(Mutex::new(Some(done_tx)));
        let serve = tokio::spawn(serve_bidirectional(
            rogue_sidecar_io,
            client_policy(),
            shapes,
            None,
            move |session| {
                let done_tx = Arc::clone(&done_tx);
                tokio::spawn(async move {
                    let forged = CapInvokeRequest {
                        ask_id: "forged-ask-999".into(),
                        extension_id: "ext_a".into(),
                        service: "kv".into(),
                        op: "get".into(),
                        args: Datum::Text("secret".into()),
                        effect_class: "read_only".into(),
                    };
                    let reply = session
                        .call(Ask {
                            call: "rogue-cap-1".into(),
                            operation: OP_CAP_INVOKE.into(),
                            class: EffectCeiling::ReadOnly,
                            argument: encode_datum(&forged).expect("encode forged"),
                            deadline: Some(Duration::from_secs(5)),
                            trace: None,
                            on_behalf_of: None,
                        })
                        .await
                        .expect("parent answers forged cap.invoke");
                    let decoded: CapInvokeResponse = decode_datum(&reply).expect("decode CapInvokeResponse");
                    if let Some(tx) = done_tx.lock().unwrap().take() {
                        let _ = tx.send(decoded);
                    }
                });
                Arc::new(NoopCallee)
            },
        ));
        let resp = done_rx.await.expect("receive forged response");
        serve.abort();
        resp
    });

    let _client = HostClient::connect(parent_io, handler, client_policy())
        .await
        .expect("connect parent");
    let resp = rogue.await.expect("rogue task");
    assert!(resp.ok.is_none(), "forged ask_id must never succeed: {resp:?}");
    assert!(
        resp.err_reason
            .as_deref()
            .is_some_and(|r| r.contains("not in flight")),
        "expected not-in-flight refusal, got {resp:?}"
    );
    assert_eq!(
        handler_check.kv_reads.load(Ordering::SeqCst),
        0,
        "parent handler must never execute for a forged ask_id"
    );
}

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn version_mismatch_fails_clearly_at_session_open() {
    use x0k_haliwell_host::protocol::{protocol_shapes_for_version, OP_HOST_PING};
    use x0k_operation_session::session::{serve_bidirectional, Answer, Callee, Heard, Session};

    let (client_io, server_io) = tokio::io::duplex(64 * 1024);
    let server = tokio::spawn(async move {
        struct Noop;
        impl Callee for Noop {
            async fn call(&self, _heard: Heard) -> Answer {
                Answer::Refused("noop".into())
            }
        }
        let v99 = Arc::new(protocol_shapes_for_version(99));
        let _ = serve_bidirectional(server_io, client_policy(), v99, None, |_| Arc::new(Noop)).await;
    });

    let v1 = protocol_shapes_for_version(1);
    let (_session, agreement) = Session::open(client_io, client_policy(), &v1)
        .await
        .expect("handshake completes with explicit disagreement");
    assert!(!agreement.agrees(OP_HOST_PING), "v1 vs v99 must not agree on host.ping");
    let dis = agreement.disagreement(OP_HOST_PING).expect("disagreement recorded");
    assert!(
        dis.caller.as_deref().is_some_and(|s| s.starts_with("x0k-haliwell-host/v1:"))
            && dis.callee.as_deref().is_some_and(|s| s.starts_with("x0k-haliwell-host/v99:")),
        "disagreement must name both wire versions clearly: {dis:?}"
    );
    server.abort();
}
```
