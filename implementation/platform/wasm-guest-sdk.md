# The WebAssembly cog guest SDK: x0k-wasm-guest

```turtle folio:document
implementation:platform\/wasm-guest-sdk a x0k:Implementation ;
    x0k:status "draft" ;
    x0k:summary "x0k-wasm-guest: minimal MIT guest SDK for authoring wasm32-unknown-unknown cogs speaking x0k-runtime-wasm's DatumArena linear-memory ABI (cog_alloc, cog_step, cog_reset), plus a ServeLoop adapter for multi-turn verb-handling extensions." ;
    x0k:concerns "wasm", "guest", "sdk", "datum-arena", "haliwell" ;
    x0k:motivatedBy architecture:haliwell-public-surface,
        intent:49bf0a79-da0f-8c62-db84-3dd60402933f ;
    folio:tangleCrate "crates/x0k-wasm-guest" ;
    folio:tangleRoot "src/lib.rs" .
```

`x0k-runtime-wasm` runs import-free `wasm32-unknown-unknown` modules over a
flat `DatumArena` linear-memory ABI: the host calls `cog_alloc(len) -> ptr`,
copies an encoded resume frame into guest memory, calls `cog_step(ptr, len) ->
(out_ptr << 32) | out_len`, and reads the encoded step reply back.

This crate is the minimal, MIT-licensed guest side of that contract. A Rust
extension author depends only on `x0k-wasm-guest`, implements `GuestCog` (for
arbitrary state machines) or `VerbHandler` (for request/reply `Serve` cogs),
and invokes `export_cog!` to emit `cog_alloc`, `cog_step`, and `cog_reset`
with reusable linear-memory buffers that satisfy warm-reset determinism.

<a name="chunk-manifest"></a><sub>[`Cargo.toml`](../../crates/x0k-wasm-guest/Cargo.toml) · `#manifest`</sub>

```toml {#manifest file="Cargo.toml"}
[package]
name = "x0k-wasm-guest"
version = "0.1.0"
edition = { workspace = true }
license = "MIT"
description = "Minimal MIT guest SDK for authoring wasm32-unknown-unknown Haliwell cogs over the DatumArena linear-memory ABI."
repository = "https://github.com/0k-dot-computer/x0k-haliwell"
readme = "../../README.md"
keywords = ["haliwell", "wasm", "wasmtime", "capabilities", "sandbox"]

[dependencies]
x0k-datum = { path = "../x0k-datum", version = "0.1.0" }

[[example]]
name = "echo_extension"
crate-type = ["cdylib"]

[[example]]
name = "v2_extension"
crate-type = ["cdylib"]
```

## Protocol types and arena codec

Every resume frame from `x0k-runtime-wasm` is a `DatumArena` map tagged by
`"resume"` (`"begin"`, `"continue"`, `"heard"`, `"ready"`, `"refused"`, or
`"interrupted"`). Every step reply is a `DatumArena` map containing `"call"`,
`"finished"`, `"faulted"`, or `{"ops": [...], "then": ...}`.

<a name="chunk-sdk-lib"></a><sub>[`src/lib.rs`](../../crates/x0k-wasm-guest/src/lib.rs) · `#sdk-lib`</sub>

```rust {#sdk-lib file="src/lib.rs"}
//! Minimal guest SDK for `wasm32-unknown-unknown` Haliwell cogs speaking
//! `x0k-runtime-wasm`'s `DatumArena` linear-memory ABI
//! (`corpora/x0k/implementation/platform/wasm-guest-sdk.md`).

use std::collections::BTreeMap;

pub use x0k_datum::arena::{DatumArenaBuilder, DatumArenaView, DatumRef, NodeId};
pub use x0k_datum::Datum;

/// An installed interface handle advertised to the guest at `Resume::Begin`.
#[derive(Clone, Debug, PartialEq, Eq)]
pub struct HandleInfo {
    pub handle: u32,
    pub interface: String,
    pub name: String,
}

/// Decoded resume frame delivered to a guest cog on each `cog_step`.
#[derive(Clone, Debug, PartialEq)]
pub enum GuestInput {
    Begin {
        input: Datum,
        handles: Vec<HandleInfo>,
        next_ticket: u32,
    },
    Continue,
    Heard {
        ticket: u32,
        result: Result<Datum, (String, String)>,
    },
    Ready {
        tickets: Vec<u32>,
    },
    Refused {
        why: String,
    },
    Interrupted {
        why: String,
    },
}

/// One effect operation issued or withdrawn in a multi-op step.
#[derive(Clone, Debug, PartialEq)]
pub enum GuestOp {
    IssueInterface {
        interface: String,
        op: String,
        arg: Datum,
    },
    IssueHandle {
        handle: u32,
        op: String,
        arg: Datum,
    },
    Withdraw {
        ticket: u32,
    },
}

/// Continuation after a multi-op step.
#[derive(Clone, Debug, PartialEq)]
pub enum GuestThen {
    Exhausted,
    Wait(Vec<u32>),
    Check(Vec<u32>),
    Finished(Datum),
    Faulted(String),
}

/// Step reply returned by a guest cog from `GuestCog::step`.
#[derive(Clone, Debug, PartialEq)]
pub enum GuestStep {
    /// Issue a single effect by interface name and wait on its ticket.
    Call {
        interface: String,
        op: String,
        arg: Datum,
    },
    /// Issue a single effect by numeric handle and wait on its ticket.
    CallHandle {
        handle: u32,
        op: String,
        arg: Datum,
    },
    /// Finish the cog cleanly with `value`.
    Finished(Datum),
    /// Fault the cog with a diagnostic message.
    Faulted(String),
    /// Issue a batch of ops and specify an explicit continuation.
    Ops {
        ops: Vec<GuestOp>,
        then: GuestThen,
    },
}

impl GuestStep {
    /// Shorthand for issuing one effect on `interface` with `op` and `arg`.
    pub fn call(interface: impl Into<String>, op: impl Into<String>, arg: Datum) -> Self {
        Self::Call { interface: interface.into(), op: op.into(), arg }
    }

    /// Shorthand for finishing with `value`.
    pub fn finish(value: Datum) -> Self {
        Self::Finished(value)
    }

    /// Shorthand for faulting with `reason`.
    pub fn fault(reason: impl Into<String>) -> Self {
        Self::Faulted(reason.into())
    }
}

/// Why a host-provided `DatumArena` resume frame could not be decoded.
#[derive(Debug, Clone, PartialEq, Eq)]
pub enum GuestDecodeError {
    Arena(String),
    MissingField(&'static str),
    UnknownResume(String),
}

impl std::fmt::Display for GuestDecodeError {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        match self {
            GuestDecodeError::Arena(why) => write!(f, "invalid input DatumArena: {why}"),
            GuestDecodeError::MissingField(name) => write!(f, "resume frame missing `{name}`"),
            GuestDecodeError::UnknownResume(tag) => write!(f, "unknown resume tag `{tag}`"),
        }
    }
}

impl std::error::Error for GuestDecodeError {}

fn arena_str<'a>(map: DatumRef<'a>, key: &str) -> Option<&'a str> {
    let field = map.get(key)?;
    field.as_str()
}

fn arena_u32(map: DatumRef<'_>, key: &str) -> Option<u32> {
    let field = map.get(key)?;
    let n = field.as_u64()?;
    u32::try_from(n).ok()
}

/// Decode a host-provided `DatumArena` resume slab into [`GuestInput`].
pub fn decode_input(bytes: &[u8]) -> Result<GuestInput, GuestDecodeError> {
    let view = match DatumArenaView::from_bytes(bytes) {
        Ok(view) => view,
        Err(err) => return Err(GuestDecodeError::Arena(format!("{err}"))),
    };
    let root = view.root();
    let tag = arena_str(root, "resume").ok_or(GuestDecodeError::MissingField("resume"))?;
    match tag {
        "begin" => {
            let input = root.get("input").map_or(Datum::Null, |v| v.to_datum());
            let next_ticket = arena_u32(root, "next_ticket").unwrap_or(0);
            let mut handles = Vec::new();
            if let Some(handles_ref) = root.get("handles") {
                if let Some(iter) = handles_ref.iter_list() {
                    for item in iter {
                        let handle = arena_u32(item, "handle").unwrap_or(0);
                        let interface = arena_str(item, "interface").unwrap_or_default().to_string();
                        let name = arena_str(item, "name").unwrap_or_default().to_string();
                        handles.push(HandleInfo { handle, interface, name });
                    }
                }
            }
            Ok(GuestInput::Begin { input, handles, next_ticket })
        }
        "continue" => Ok(GuestInput::Continue),
        "heard" => {
            let ticket = arena_u32(root, "ticket").ok_or(GuestDecodeError::MissingField("ticket"))?;
            if let Some(ok) = root.get("ok") {
                Ok(GuestInput::Heard { ticket, result: Ok(ok.to_datum()) })
            } else if let Some(err) = root.get("err") {
                let kind = arena_str(err, "kind").unwrap_or("error").to_string();
                let detail = arena_str(err, "detail").unwrap_or_default().to_string();
                Ok(GuestInput::Heard { ticket, result: Err((kind, detail)) })
            } else {
                Err(GuestDecodeError::MissingField("ok|err"))
            }
        }
        "ready" => {
            let mut tickets = Vec::new();
            if let Some(tickets_ref) = root.get("tickets") {
                if let Some(iter) = tickets_ref.iter_list() {
                    for item in iter {
                        if let Some(n) = item.as_u64() {
                            if let Ok(t) = u32::try_from(n) {
                                tickets.push(t);
                            }
                        }
                    }
                }
            }
            Ok(GuestInput::Ready { tickets })
        }
        "refused" => {
            let why = arena_str(root, "why").unwrap_or_default().to_string();
            Ok(GuestInput::Refused { why })
        }
        "interrupted" => {
            let why = arena_str(root, "why").unwrap_or_default().to_string();
            Ok(GuestInput::Interrupted { why })
        }
        other => Err(GuestDecodeError::UnknownResume(other.to_string())),
    }
}

/// Encode a [`GuestStep`] into `out` as a `DatumArena` slab matching `x0k-runtime-wasm`.
pub fn encode_step_into(step: &GuestStep, builder: &mut DatumArenaBuilder, out: &mut Vec<u8>) {
    builder.clear();
    let root = match step {
        GuestStep::Call { interface, op, arg } => {
            let arg_id = builder.encode_datum(arg);
            let iface_id = builder.text(interface);
            let op_id = builder.text(op);
            let call_id = builder.map_sorted(&[("arg", arg_id), ("interface", iface_id), ("op", op_id)]);
            builder.map_sorted(&[("call", call_id)])
        }
        GuestStep::CallHandle { handle, op, arg } => {
            let arg_id = builder.encode_datum(arg);
            let handle_id = builder.u64(u64::from(*handle));
            let op_id = builder.text(op);
            let call_id = builder.map_sorted(&[("arg", arg_id), ("handle", handle_id), ("op", op_id)]);
            builder.map_sorted(&[("call", call_id)])
        }
        GuestStep::Finished(value) => {
            let val_id = builder.encode_datum(value);
            builder.map_sorted(&[("finished", val_id)])
        }
        GuestStep::Faulted(reason) => {
            let msg_id = builder.text(reason);
            builder.map_sorted(&[("faulted", msg_id)])
        }
        GuestStep::Ops { ops, then } => {
            let mut op_ids = Vec::with_capacity(ops.len());
            for op in ops {
                let node = match op {
                    GuestOp::IssueInterface { interface, op, arg } => {
                        let arg_id = builder.encode_datum(arg);
                        let iface_id = builder.text(interface);
                        let op_id = builder.text(op);
                        let issue = builder.map_sorted(&[("arg", arg_id), ("interface", iface_id), ("op", op_id)]);
                        builder.map_sorted(&[("issue", issue)])
                    }
                    GuestOp::IssueHandle { handle, op, arg } => {
                        let arg_id = builder.encode_datum(arg);
                        let handle_id = builder.u64(u64::from(*handle));
                        let op_id = builder.text(op);
                        let issue = builder.map_sorted(&[("arg", arg_id), ("handle", handle_id), ("op", op_id)]);
                        builder.map_sorted(&[("issue", issue)])
                    }
                    GuestOp::Withdraw { ticket } => {
                        let t_id = builder.u64(u64::from(*ticket));
                        builder.map_sorted(&[("withdraw", t_id)])
                    }
                };
                op_ids.push(node);
            }
            let ops_list = builder.list(&op_ids);
            let then_id = match then {
                GuestThen::Exhausted => builder.text("exhausted"),
                GuestThen::Wait(tickets) => {
                    let ids: Vec<NodeId> = tickets.iter().map(|t| builder.u64(u64::from(*t))).collect();
                    let list = builder.list(&ids);
                    builder.map_sorted(&[("wait", list)])
                }
                GuestThen::Check(tickets) => {
                    let ids: Vec<NodeId> = tickets.iter().map(|t| builder.u64(u64::from(*t))).collect();
                    let list = builder.list(&ids);
                    builder.map_sorted(&[("check", list)])
                }
                GuestThen::Finished(value) => {
                    let val_id = builder.encode_datum(value);
                    builder.map_sorted(&[("finished", val_id)])
                }
                GuestThen::Faulted(reason) => {
                    let msg_id = builder.text(reason);
                    builder.map_sorted(&[("faulted", msg_id)])
                }
            };
            builder.map_sorted(&[("ops", ops_list), ("then", then_id)])
        }
    };
    builder.finish_into(root, out);
}

/// Low-level trait for a WebAssembly cog running under `x0k-runtime-wasm`.
pub trait GuestCog: Sized {
    fn new() -> Self;
    fn step(&mut self, input: GuestInput) -> GuestStep;
    fn reset(&mut self) {
        *self = Self::new();
    }
}

/// Result of one turn of a [`VerbHandler`].
#[derive(Clone, Debug, PartialEq)]
pub enum VerbOutcome {
    /// Reply to the caller with `value` and return to waiting for the next request.
    Reply(Datum),
    /// Issue a host effect on `interface` (`op`, `arg`); [`VerbHandler::on_effect`]
    /// will be called with the reply before completing the verb.
    Call {
        interface: String,
        op: String,
        arg: Datum,
    },
    /// Reply with an error object `{"error": reason}` and stay alive for the next request.
    Error(String),
}

/// High-level trait for a long-lived extension cog serving verbs over `Serve::next` / `Serve::reply`.
pub trait VerbHandler: Default {
    /// Handle an incoming verb invocation (`entry`, `body`).
    fn on_verb(&mut self, entry: &str, body: Datum) -> VerbOutcome;

    /// Handle the reply from an effect previously requested via [`VerbOutcome::Call`].
    fn on_effect(&mut self, result: Result<Datum, (String, String)>) -> VerbOutcome {
        match result {
            Ok(v) => VerbOutcome::Reply(v),
            Err((kind, detail)) => VerbOutcome::Error(format!("{kind}: {detail}")),
        }
    }
}

#[derive(Clone, Debug, PartialEq)]
enum ServePhase {
    AwaitNext,
    AwaitEffect { caller: Datum },
    AwaitReplyAck,
}

/// Adapts any [`VerbHandler`] into a long-lived [`GuestCog`] speaking the machine's
/// `Serve::next` / `Serve::reply` protocol.
pub struct ServeLoop<H: VerbHandler> {
    handler: H,
    phase: ServePhase,
}

impl<H: VerbHandler> Default for ServeLoop<H> {
    fn default() -> Self {
        Self { handler: H::default(), phase: ServePhase::AwaitNext }
    }
}

impl<H: VerbHandler> ServeLoop<H> {
    fn apply_outcome(&mut self, caller: Datum, outcome: VerbOutcome) -> GuestStep {
        match outcome {
            VerbOutcome::Reply(value) => {
                self.phase = ServePhase::AwaitReplyAck;
                let mut map = BTreeMap::new();
                map.insert("to".to_string(), caller);
                map.insert("value".to_string(), value);
                GuestStep::call("Serve", "reply", Datum::Map(map))
            }
            VerbOutcome::Error(msg) => {
                self.phase = ServePhase::AwaitReplyAck;
                let mut err_obj = BTreeMap::new();
                err_obj.insert("error".to_string(), Datum::Text(msg));
                let mut map = BTreeMap::new();
                map.insert("to".to_string(), caller);
                map.insert("value".to_string(), Datum::Map(err_obj));
                GuestStep::call("Serve", "reply", Datum::Map(map))
            }
            VerbOutcome::Call { interface, op, arg } => {
                self.phase = ServePhase::AwaitEffect { caller };
                GuestStep::call(interface, op, arg)
            }
        }
    }
}

impl<H: VerbHandler> GuestCog for ServeLoop<H> {
    fn new() -> Self {
        Self::default()
    }

    fn step(&mut self, input: GuestInput) -> GuestStep {
        match input {
            GuestInput::Begin { .. } => {
                self.phase = ServePhase::AwaitNext;
                GuestStep::call("Serve", "next", Datum::Null)
            }
            GuestInput::Continue => GuestStep::call("Serve", "next", Datum::Null),
            GuestInput::Heard { result, .. } => match std::mem::replace(&mut self.phase, ServePhase::AwaitNext) {
                ServePhase::AwaitNext => match result {
                    Ok(Datum::Map(mut req)) => {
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
                    Ok(_) => GuestStep::call("Serve", "next", Datum::Null),
                    Err((kind, detail)) => GuestStep::fault(format!("Serve::next failed ({kind}): {detail}")),
                },
                ServePhase::AwaitEffect { caller } => {
                    let outcome = self.handler.on_effect(result);
                    self.apply_outcome(caller, outcome)
                }
                ServePhase::AwaitReplyAck => GuestStep::call("Serve", "next", Datum::Null),
            },
            GuestInput::Refused { why } => match std::mem::replace(&mut self.phase, ServePhase::AwaitNext) {
                ServePhase::AwaitEffect { caller } => {
                    let outcome = self.handler.on_effect(Err(("refused".to_string(), why)));
                    self.apply_outcome(caller, outcome)
                }
                _ => GuestStep::fault(format!("effect refused: {why}")),
            },
            GuestInput::Ready { .. } => GuestStep::call("Serve", "next", Datum::Null),
            GuestInput::Interrupted { why } => GuestStep::fault(format!("interrupted: {why}")),
        }
    }
}

/// Reusable linear-memory runtime backing `export_cog!`.
pub struct GuestRuntime<C: GuestCog> {
    cog: C,
    builder: DatumArenaBuilder,
    in_buf: Vec<u8>,
    out_buf: Vec<u8>,
}

impl<C: GuestCog> GuestRuntime<C> {
    pub fn new() -> Self {
        Self {
            cog: C::new(),
            builder: DatumArenaBuilder::with_capacity(64, 1024),
            in_buf: Vec::with_capacity(4096),
            out_buf: Vec::with_capacity(4096),
        }
    }

    pub fn alloc(&mut self, len: i32) -> i32 {
        let len = usize::try_from(len).unwrap_or(0);
        self.in_buf.resize(len, 0);
        self.in_buf.as_mut_ptr() as usize as i32
    }

    pub fn step_slice(&mut self, input_bytes: &[u8]) -> &[u8] {
        let step = match decode_input(input_bytes) {
            Ok(input) => self.cog.step(input),
            Err(why) => GuestStep::Faulted(why.to_string()),
        };
        encode_step_into(&step, &mut self.builder, &mut self.out_buf);
        &self.out_buf
    }

    /// Invoke one step from raw guest memory `(ptr, len)` and return `(out_ptr << 32) | out_len`.
    ///
    /// # Safety
    /// `ptr` and `len` must refer to a readable byte slice written by the host into linear memory.
    pub unsafe fn step_raw(&mut self, ptr: i32, len: i32) -> i64 {
        let len = usize::try_from(len).unwrap_or(0);
        let bytes = if ptr == self.in_buf.as_ptr() as usize as i32 && len <= self.in_buf.len() {
            self.in_buf[..len].to_vec()
        } else if len == 0 {
            Vec::new()
        } else {
            std::slice::from_raw_parts(ptr as usize as *const u8, len).to_vec()
        };
        let out = self.step_slice(&bytes);
        let out_ptr = out.as_ptr() as usize as u64;
        let out_len = out.len() as u64;
        ((out_ptr << 32) | (out_len & 0xffff_ffff)) as i64
    }

    pub fn reset(&mut self) {
        self.cog.reset();
        self.builder.clear();
        self.in_buf.clear();
        self.out_buf.clear();
    }
}

impl<C: GuestCog> Default for GuestRuntime<C> {
    fn default() -> Self {
        Self::new()
    }
}

/// Export `cog_alloc`, `cog_step`, and `cog_reset` for a [`GuestCog`] implementation.
#[macro_export]
macro_rules! export_cog {
    ($cog:ty) => {
        static mut __X0K_GUEST_RUNTIME: ::core::option::Option<$crate::GuestRuntime<$cog>> =
            ::core::option::Option::None;

        #[inline]
        fn __x0k_guest_rt() -> &'static mut $crate::GuestRuntime<$cog> {
            // SAFETY: wasm32 guest instances execute single-threaded per Store; the static slot
            // is initialized lazily once and never aliased concurrently.
            unsafe {
                let slot = ::core::ptr::addr_of_mut!(__X0K_GUEST_RUNTIME);
                if (*slot).is_none() {
                    *slot = ::core::option::Option::Some($crate::GuestRuntime::new());
                }
                (*slot).as_mut().expect("guest runtime initialized")
            }
        }

        #[no_mangle]
        pub extern "C" fn cog_alloc(len: i32) -> i32 {
            __x0k_guest_rt().alloc(len)
        }

        #[no_mangle]
        pub extern "C" fn cog_step(ptr: i32, len: i32) -> i64 {
            // SAFETY: the host writes `len` bytes into the linear-memory buffer returned by
            // `cog_alloc` immediately before calling `cog_step`.
            unsafe { __x0k_guest_rt().step_raw(ptr, len) }
        }

        #[no_mangle]
        pub extern "C" fn cog_reset() {
            __x0k_guest_rt().reset();
        }
    };
}

#[cfg(test)]
mod tests {
    use super::*;

    #[derive(Default)]
    struct EchoVerb;

    impl VerbHandler for EchoVerb {
        fn on_verb(&mut self, entry: &str, body: Datum) -> VerbOutcome {
            match entry {
                "ping" => VerbOutcome::Reply(body),
                "delegate" => VerbOutcome::Call {
                    interface: "host".into(),
                    op: "read".into(),
                    arg: body,
                },
                other => VerbOutcome::Error(format!("unknown verb: {other}")),
            }
        }
    }

    #[test]
    fn serve_loop_encodes_next_effect_and_reply_round_trip() {
        let mut rt = GuestRuntime::<ServeLoop<EchoVerb>>::new();
        let mut b = DatumArenaBuilder::new();
        let r = b.text("begin");
        let h = b.list(&[]);
        let i = b.null();
        let t = b.u64(0);
        let root = b.map_sorted(&[("handles", h), ("input", i), ("next_ticket", t), ("resume", r)]);
        let begin_bytes = b.finish(root);

        let out = rt.step_slice(&begin_bytes);
        let view = DatumArenaView::from_bytes(out).expect("valid arena");
        let call = view.root().get("call").expect("call");
        assert_eq!(arena_str(call, "interface"), Some("Serve"));
        assert_eq!(arena_str(call, "op"), Some("next"));

        let mut b2 = DatumArenaBuilder::new();
        let req_datum = Datum::Map(BTreeMap::from([
            ("from".into(), Datum::Text("caller-1".into())),
            ("arg".into(), Datum::Map(BTreeMap::from([
                ("entry".into(), Datum::Text("delegate".into())),
                ("body".into(), Datum::Text("hello".into())),
            ]))),
        ]));
        let ok = b2.encode_datum(&req_datum);
        let res = b2.text("heard");
        let tk = b2.u64(0);
        let m2 = b2.map_sorted(&[("ok", ok), ("resume", res), ("ticket", tk)]);
        let heard_bytes = b2.finish(m2);
        let out2 = rt.step_slice(&heard_bytes);
        let view2 = DatumArenaView::from_bytes(out2).expect("valid arena");
        let call2 = view2.root().get("call").expect("call2");
        assert_eq!(arena_str(call2, "interface"), Some("host"));
        assert_eq!(arena_str(call2, "op"), Some("read"));

        let mut b3 = DatumArenaBuilder::new();
        let ok3 = b3.text("host-answer");
        let res3 = b3.text("heard");
        let tk3 = b3.u64(1);
        let m3 = b3.map_sorted(&[("ok", ok3), ("resume", res3), ("ticket", tk3)]);
        let heard3 = b3.finish(m3);
        let out3 = rt.step_slice(&heard3);
        let view3 = DatumArenaView::from_bytes(out3).expect("valid arena");
        let call3 = view3.root().get("call").expect("call3");
        assert_eq!(arena_str(call3, "op"), Some("reply"));
        let arg3 = call3.get("arg").expect("arg3");
        assert_eq!(arena_str(arg3, "to"), Some("caller-1"));
        assert_eq!(arena_str(arg3, "value"), Some("host-answer"));
    }
}
```

## Reference `wasm32-unknown-unknown` extension guests

Two minimal `cdylib` examples compile directly to `wasm32-unknown-unknown`
(`cargo build -p x0k-wasm-guest --examples --target wasm32-unknown-unknown`)
and exercise the full `ServeLoop` verb-handler lifecycle: normal replies,
declared host-edge calls, undeclared/over-ceiling/authority probes, infinite
loops (fuel/epoch metering), oversized allocation (64 MiB linear-memory cap),
and hot-swap upgrades (`echo_extension` -> `v2_extension`).

<a name="chunk-echo-extension"></a><sub>[`examples/echo_extension.rs`](../../crates/x0k-wasm-guest/examples/echo_extension.rs) · `#echo-extension`</sub>

```rust {#echo-extension file="examples/echo_extension.rs"}
//! Reference `wasm32-unknown-unknown` extension guest for Haliwell conformance tests.

use std::collections::BTreeMap;
use x0k_wasm_guest::{export_cog, Datum, ServeLoop, VerbHandler, VerbOutcome};

#[derive(Default)]
struct EchoExtension {
    calls: u64,
}

impl VerbHandler for EchoExtension {
    fn on_verb(&mut self, entry: &str, body: Datum) -> VerbOutcome {
        self.calls += 1;
        match entry {
            "ping" => {
                let mut out = BTreeMap::new();
                out.insert("version".into(), Datum::Text("v1".into()));
                out.insert("calls".into(), Datum::Integer(self.calls.into()));
                out.insert("echo".into(), body);
                VerbOutcome::Reply(Datum::Map(out))
            }
            "read_kv" => VerbOutcome::Call {
                interface: "kv".into(),
                op: "get".into(),
                arg: body,
            },
            "write_kv" => VerbOutcome::Call {
                interface: "kv".into(),
                op: "set".into(),
                arg: body,
            },
            "call_undeclared" => VerbOutcome::Call {
                interface: "secret".into(),
                op: "leak".into(),
                arg: body,
            },
            "call_privileged" => VerbOutcome::Call {
                interface: "admin".into(),
                op: "deploy".into(),
                arg: body,
            },
            "spin" => {
                let mut acc: u64 = 0;
                loop {
                    acc = acc.wrapping_add(1);
                    core::hint::black_box(acc);
                }
            }
            "oom" => {
                let mut chunks: Vec<Vec<u8>> = Vec::new();
                for _ in 0..128 {
                    let mut v = Vec::with_capacity(1024 * 1024);
                    v.resize(1024 * 1024, 0xAA);
                    chunks.push(core::hint::black_box(v));
                }
                VerbOutcome::Reply(Datum::Integer((chunks.len() as u64).into()))
            }
            other => VerbOutcome::Error(format!("unknown verb `{other}`")),
        }
    }
}

export_cog!(ServeLoop<EchoExtension>);
```

<a name="chunk-v2-extension"></a><sub>[`examples/v2_extension.rs`](../../crates/x0k-wasm-guest/examples/v2_extension.rs) · `#v2-extension`</sub>

```rust {#v2-extension file="examples/v2_extension.rs"}
//! Upgraded v2 `wasm32-unknown-unknown` extension guest for hot-swap proofs.

use std::collections::BTreeMap;
use x0k_wasm_guest::{export_cog, Datum, ServeLoop, VerbHandler, VerbOutcome};

#[derive(Default)]
struct V2Extension;

impl VerbHandler for V2Extension {
    fn on_verb(&mut self, entry: &str, body: Datum) -> VerbOutcome {
        match entry {
            "ping" => {
                let mut out = BTreeMap::new();
                out.insert("version".into(), Datum::Text("v2".into()));
                out.insert("echo".into(), body);
                VerbOutcome::Reply(Datum::Map(out))
            }
            other => VerbOutcome::Error(format!("v2 unknown verb `{other}`")),
        }
    }
}

export_cog!(ServeLoop<V2Extension>);
```
