# The edge ABI: what an edge library promises a host

```turtle folio:document
implementation:plan-vm\/edge-abi a x0k:Implementation ;
    x0k:status "draft" ;
    x0k:summary "The edge ABI, version 1: the one C entry a native edge library exports, the symbol that declares its version, every return code, the JSON envelope in and out, threading and lifetime, five optional features (what an edge recorded, the datum codec, an open entry handed the run context, a call's position with the cancel and probe entries it makes possible, the scopes and places entries that state what a library's grant bounds), the tag registry that binds an operation to an entry, and a conformance test any edge library can run." ;
    x0k:concerns "plan", "edges", "interfaces", "versioning", "abi", "conformance" ;
    x0k:cites implementation:plan-vm\/vm-host,
        implementation:plan-vm\/vm-server,
        implementation:substrate\/artifact-admission ;
    x0k:constrainedBy architecture:plan-vm-public-surface,
        architecture:core-and-edges,
        architecture:effect-identity ;
    x0k:motivatedBy intent:0bfca204-4f90-46f7-b2b2-85e5d9788cef,
        intent:692a039a-28ba-48ee-910d-e5ae87f5f8db ;
    folio:tangleCrate "crates/x0k-edge-abi" ;
    folio:tangleRoot "src/lib.rs" .
```

An edge is native code that touches the world. A program never calls it;
it yields an effect, and `vm_host` performs that effect by calling an entry
in an edge library the operation is bound to
(`x0k:implementation/plan-vm/vm-host`, "Edges bound by tag").
`x0k:architecture/plan-vm-public-surface` makes the edge side of that call
part of what x0k-plan ships: an outside author who writes an edge for
plan-vm writes it to this ABI, and it is versioned with the runtime. What
the operation means (its request, its answer, its recovery under
`x0k:architecture/effect-identity`) is the shared host interface's, not
this chapter's; this chapter fixes how any operation's bytes cross.

Alice writes an edge in C that answers `{"ok":true}` to the request `{}`.
This chapter is what she reads to know what her library must export, what
a host will hand her entry, what she may answer, and what a host refuses.
The conformance test at the end is how she checks she read it right
before any host binds her library.

The contract has the shape the seed format and the `vm_server` protocol
have: a version, a list of what each side may rely on, every code named,
and the refusals a host makes by name.

## Version 1

### The entry

An edge library exports one or more entries, each a C function of this
type:

```c
int32_t entry(const uint8_t *request, size_t request_len,
              uint8_t *out, size_t out_cap);
```

Its name is the library's to choose; the binding names it (below). The
host calls it once per effect:

- `request` points at `request_len` readable bytes, the request. When
  `request_len` is `0`, `request` is not null but may not be read.
- `out` points at `out_cap` writable bytes, the buffer the answer goes
  in. It is never null. `vm_host` hands `ANSWER_CAP` bytes (64 MiB); a
  capability binding hands its declared cap, at most that.
- The entry writes its answer to `out[0..n]` and returns `n`, with
  `0 <= n <= out_cap`, or it returns a negative code and the answer is
  not read.
- Both buffers are the host's for the call alone. The entry keeps no
  pointer into either after it returns.

### The codes

| code | name | meaning |
|---|---|---|
| `n >= 0` | answer | `n` bytes of answer were written to `out` |
| `-1` | `out-too-small` | the answer does not fit `out_cap`; nothing was written past `out_cap` |
| `-2` | `null-request` | `request` is null with a nonzero length; a host never passes it |
| `-3` | `null-out` | `out` is null with a nonzero capacity; a host never passes it |
| `-6` | `answer-too-long` | the answer is longer than an `int32_t` can report |
| `-7` | `panicked` | the entry's own code panicked and it caught the panic; nothing was written (below) |
| `-4`, `-5`, `-8` to `-15` | reserved | for later versions of this ABI; no entry returns them |
| `-16` and below | the edge's own | a refusal the edge names in its own contract |
| `INT32_MIN` | `answer-past-cap` | the host's, never an entry's: an entry returned a length past `out_cap` |

A negative code is a refusal of the call, not an answer: the host records
the effect as refused by that code and hands the method nothing. In
particular `-1` says the operation may have run and its answer was lost,
not that it did not run; the host never asks again with a larger buffer, because it
already handed the largest it gives, and whether the operation may run
again is its recovery contract's to say. A request an entry can read but
not perform is answered, not refused (below). The codes `-1`, `-2`, `-3`
and `-6` are the ones every Servitor edge already returned; version 1
names them rather than inventing others. `-7` is the one code that is not a
refusal of the call: the entry failed, and a host does not record the effect
as refused (Panics and aborts, below).

`null-request` and `null-out` exist for hosts that are not this one. An
entry that is handed `out == NULL` with `out_cap == 0` may answer the
length its answer would take (some Servitor edges do), but no host of
this ABI asks it: asking would perform the operation twice.

### JSON in, JSON out

The request is one JSON text, UTF-8, with no trailing NUL; its shape is the
operation's to state. The answer is one JSON object, UTF-8, with no
trailing NUL — the **envelope**:

```json
{"ok": true, ...}
{"ok": false, "error": "<why, as text>", ...}
```

`ok` is required and boolean. When it is `false`, `error` is required and
is text. Every other field is the operation's. A request the entry cannot
read — not JSON, not the operation's shape, empty — is answered
`{"ok": false, "error": ...}`, never with a negative code and never by
ending the process: the method hears a refusal it can act on. An operation
whose interface reserves requests of its own outside JSON (the lifecycle
requests `s` and `x` that `x0k:implementation/substrate/artifact-admission`
binds for an edge with an owner) is still answered with an envelope.

The host carries bytes, so a method hands a request as the Nat whose
little-endian bytes it is and hears the answer the same way; bytes ending
in NUL would not survive that round trip, which no JSON text needs. The
host reads neither side on the method's behalf: the envelope is a promise
an edge makes to the methods that call it, and the conformance test is
where it is checked. The one field a host reads out of an answer is
`recorded`, and the one binding under which it reads the whole envelope is
a datum binding; both are optional features ("Optional features", below).

### Panics and aborts

An entry never unwinds out of itself and never ends its process. A
panic, an exception, or an abort inside one call would otherwise end the
host and every execution in it, and a resumed execution would find the
effect asked and unanswered. A Rust edge wraps its body in
`catch_unwind` and leaves the profile's `panic` setting at `unwind`;
`panic = "abort"` breaks this rule rather than keeping it, and since
Rust 1.81 an unwind that reaches an `extern "C"` function aborts the
process anyway. A host cannot catch what crosses the boundary; it can only
die of it.

What an entry catches it reports by what it is. A request the operation
cannot perform is answered `{"ok": false, "error": ...}`, the refusal the
method hears. A panic, an exception or another fault of the entry's own
code is no answer to the request: the entry returns `-7` (`panicked`) and
writes nothing. A host hears `panicked` as a failure of its own, since the
library's code runs in its process: `vm_host` raises the panic again in
its loop and records the execution as failed
(`x0k:implementation/plan-vm/vm-host`, "Edges bound by tag"), where a
refusal would leave the effect for a resume to ask again. A host that does
not know the code refuses the call by it, as it refuses any reserved code.

### Threads and re-entry

An entry may be called from any thread, and from several at once. One
library is one object per process, whatever binds it (the loader keeps
one object per name, `x0k:implementation/plan-vm/vm-host`, "One name per
content"), and a host runs executions on several threads, as Servitor
does. The host never calls an entry from inside a call to the same
library: version 1 has no callback.

An entry's work is done when it returns. Threads it started for the call
have stopped. An operation whose interface declares an owner with
`open` and `close` (`artifact-admission`'s bound edges) may keep work
running between them; quiescence after `close` is that interface's
contract, not this ABI's.

### Lifetime

A library is loaded at its first call (`edges::EdgeLibrary`) or when its
binding is admitted (`edges::pinned::Artifact`), and its initializers run
then, once per distinct content per process. It is never unloaded:
`EdgeLibrary` leaks its handle, and a pinned library stays resident for
the life of the process once the loader has registered a thread-local
destructor for it. No finalizer of the library can be relied on to run
before the process exits. A replacement is a new load: of new content, by
the pinned loader; or of the path again after `invalidate_edge_libraries`
moves the generation, which the operating system may answer with the
object it already holds.

## Optional features

Four things a version-1 edge may do and need not. None moves the version:
an edge that uses none is a version-1 edge as it stands, and a host that
knows none of them still carries every answer ("Changing the ABI").

### What an edge recorded

An answer's envelope may carry one more field the host reads:

```json
{"ok": true, ..., "recorded": {"result_refs": ["sha256:9f2c..."]}}
```

`recorded`, when present, is a JSON object. The host lifts it out of the
answer and writes its fields beside the answer's value in the effect's
`eff_result` row (`x0k:implementation/plan-vm/vm-host`, `Answer.recorded`),
which is where a reader that folds the journal finds them. It is how an
edge says something about the effect that the method does not need to hear
and a reader does: the references an answer holds, the child a spawn
started. The fields are the operation's to name, except that the row's own
(`execution`, `program`, `value`, `position`, `spent`, `child_spent`) are
the host's and a recorded field of one of those names is replaced by it.

Under the bytes codec the method still hears the answer as the edge wrote
it, `recorded` included: the host copies the field and changes no byte. A
`recorded` that is not an object refuses the effect by name. A host that
does not know the field carries the answer and records nothing beside it,
so an edge may not rely on `recorded` for anything the method must hear.

### The datum codec

A binding declares how its operation's request and answer cross. The
**bytes** codec is the one above, and what a binding that names none
declares. Under the **datum** codec the request is the method's argument
itself, as the value table every plan-vm line carries
(`x0k:implementation/plan-vm/codec`, `dump_data_table`):

```json
{"root": 2, "table": [["n", "1"], ["n", "7"], ["a", 0, 1]]}
```

and the answer's envelope carries the value the method hears the same way:

```json
{"ok": true, "value": {"root": 0, "table": [["n", "8"]]}, "recorded": {...}}
{"ok": false, "error": "<why, as text>"}
```

So an operation whose request is a constructor, as every walker operation's
is, is heard as one, with no encoding of its own inside a Nat of bytes.
Under this codec the host does read the envelope: `value` is required when
`ok` is `true` and must be a value table, and `{"ok": false}` refuses the
effect with the edge's `error`, since there is no datum to hand the method.
A refusal the method should hear and act on is a datum the operation's
interface names, answered under `"ok": true`.

### The json codec

Under the **json** codec the request is the method's argument as plain
JSON, and the answer's `value` is plain JSON the method hears. The method's
side of it is the Gallowglass standard library's `Core.Json`, the data a
cell's fold already speaks (`x0k:implementation/plan-vm/cell-data`): the
host reads the argument's value table as that data and hands the entry its
JSON, and writes the answer's JSON back as that data. Bob's mail edge,
asked by a body for one message:

```json
{"account": "bob", "id": 41}
{"ok": true, "value": {"subject": "rates", "unread": true}}
```

This is the codec for an entry that speaks JSON and knows nothing of PLAN,
which is every service edge a host offers through the runtime contract. A
datum entry reads value tables because the method's value is the
operation's interface; a json entry reads JSON because its interface was
JSON before any method asked it. The envelope is read as under the datum
codec, and what JSON cannot say crosses neither way: an argument that is
no `Core.Json` value refuses the effect before the entry is called, and an
answer `Core.Json` cannot carry (a string ending in NUL, nesting past the
data bound) refuses it after.

The codec is declared by the binding, never negotiated: the same suffix
says it wherever a library entry is bound (`--edge <op>=<library>:<entry>:datum`),
and the conformance test checks an entry under the codec its binding
declares. An entry speaks one codec; a library may export entries of each.

### Open, and the run context

A library may export one more entry:

```c
int32_t x0k_edge_open(const uint8_t *context, size_t context_len);
```

A host that finds it calls it once per process, before the first call to
any entry of the library, with the run context: the bytes of the JSON text
the host was started with (`vm_host --context <json>`), or no bytes when
it was started with none, in which case `context` is not null and may not
be read. It answers `0` when the library is open. Any other code refuses:
the host binds no entry of the library and names the code, and does not
ask again in that process. A library that exports no `x0k_edge_open`
needs no context and is bound without one. Like an entry, it never unwinds
and never ends its process, and the bytes are the host's for the call
alone.

The context is deployment, never semantics. It may say where a library
reads or writes (a directory, a drive's name, a store), and nothing in it
may change what an operation means. An answer the method consumes reaches
it only as a recorded `eff_result`, so a resume in another process, under
another context, reads the row and never asks again. The context is in no
execution's admitted identity for the same reason.

Once per process means one context per library per process. A second
binding of the same library that offers the same context, or none, finds
it open; one that offers another context is refused by name, because the
library was already told otherwise. There is no close: a library that was
opened stays loaded for the life of the process.

### A call's position: cancel and probe

A host that journals its effects knows where each call stands in its cog:
the position of the attempt's row. A library told that position can name
the call later, and two things the effect recovery contract needs become
possible: stopping a call its caller withdrew, and saying, after a crash,
whether a call with no recorded answer happened
(`x0k:implementation/platform/runtime-contract`, `Canceller` and
`Probed`). A library may export three more entries for them:

```c
int32_t x0k_edge_call_at(const uint8_t *entry, size_t entry_len, uint64_t position,
                         const uint8_t *request, size_t request_len, uint8_t *out, size_t out_cap);
int32_t x0k_edge_cancel(const uint8_t *entry, size_t entry_len, uint64_t position);
int32_t x0k_edge_probe(const uint8_t *entry, size_t entry_len, uint64_t position,
                       const uint8_t *request, size_t request_len, uint8_t *out, size_t out_cap);
```

- `x0k_edge_call_at` is the entry named `entry`, called for the call at
  `position`: the same request, answer, buffer rule and codes as the entry
  itself. A host that knows the position calls it in the entry's place
  when the library exports it.
- `x0k_edge_cancel` stops what can still be stopped of the call of `entry`
  at `position`, and answers `0`. The call then answers how far it got,
  `{"ok": false, "error": ..., "failure": "not-performed"}` when nothing
  reached the world and `"unknown"` when the act had begun. It is called
  from another thread than the call's, and may come before the call begins
  or after it ends.
- `x0k_edge_probe` says what the world shows of the call of `entry` at
  `position` on `request`, a call that began and has no recorded answer.
  Its answer is the envelope with one more field, `probed`:

```json
{"ok": true, "probed": "happened", "value": ..., "recorded": {...}}
{"ok": true, "probed": "continued", "value": ..., "continuation": ...}
{"ok": true, "probed": "not-happened", "why": "<text>"}
{"ok": true, "probed": "ask-again", "why": "<text>"}
{"ok": true, "probed": "unknowable"}
```

These are the contract's five findings, and `value` crosses as an answer's
does. A library that exports none of the three is called through its
entries alone: its calls run to their answers when withdrawn, and a probe
of one finds it unknowable, so the operation's recovery parks it. That is
the poorer form, and the host supplies it; a library that can say more
exports what it can.

### What a library's grant bounds: scopes and places

A library may hold a grant of its own: a host offered as a library is
reached only under the grant it was made with
(`x0k:implementation/platform/runtime-library`). A grant bounds arguments
as well as operations: per command scope, the scopes each named argument
must lie within, and per operation, where each bounded argument lies in a
request (`x0k:implementation/platform/runtime-contract`, `ArgumentScopes`
and `ArgumentPlaces`). A host that journals its effects holds an effect
to those bounds at its boundary, before any handler, and records the
refusal. A library tells the host its bounds by exporting two more
entries:

```c
int32_t x0k_edge_scopes(uint8_t *out, size_t out_cap);
int32_t x0k_edge_places(const uint8_t *entry, size_t entry_len, uint8_t *out, size_t out_cap);
```

- `x0k_edge_scopes` writes the argument scopes the library's grant holds
  every request to, as one JSON object:
  `{"/service/log": {"stream": ["drive-7"]}}`. They do not change while
  the library is open, so a host reads them once, after `x0k_edge_open`.
- `x0k_edge_places` writes where each argument the library bounds lies in
  a request of the entry named `entry`, as one JSON object:
  `{"stream": [{"text": {"path": ["entry", "stream"], "prefix": ""}}]}`,
  the places tried in order. An argument it names no place for lies in
  the request's top-level text field of its name.

Both answer as an entry does, the length written or a negative code,
under the same buffer rule. Neither writes the envelope: what they write
is the statement itself, and `{}` states nothing.

A statement narrows a host's binding and never widens it. A host narrows
each binding the library answers by the scopes it states, so an effect
outside them is refused before the library is called, and the library's
own admission still holds its grant. A library that exports neither entry
states nothing: the host bounds no argument of it, and only the library
refuses a call outside its grant. That is the poorer form, and it fails
closed, because the library's refusal still holds; the host supplies it
by reading a missing entry as `{}`. A statement the host cannot read is
read as `{}` too, and named.

## Which version a library speaks

A library declares the ABI version it speaks by exporting:

```c
uint32_t x0k_edge_abi_version(void);   /* returns 1 */
```

A Rust edge exports it as
`#[no_mangle] pub extern "C" fn x0k_edge_abi_version() -> u32 { 1 }`. It is
a function, not a data symbol, because a function is what every language
that can export the entry can also export, and a host reads it the way it
reads the entry.

The host reads it before it binds any entry of the library, once per
loaded object, in both loaders: the path loader `vm_host`'s `--edge` uses
and the pinned loader capability bindings use. A library that answers
another version is refused by name, before any entry is bound:

```text
edge "fetch" refused: /opt/edges/libfetch.so exports x0k_edge_abi_version 2, and this host speaks edge ABI 1
```

A library that exports no version symbol is bound as version 1 **through
the 0.2 releases** of x0k-plan, with a warning each time it is opened;
from **0.3.0** it is refused. That is the grace period, and refusing at
once was the other choice. Every edge Servitor ships today exports no
version symbol, its carrier binds them on every drive, and the change that
adds the symbol is one line per library that belongs to Servitor, not to
this runtime. Refusing now would break every drive the day this landed;
binding a library that says nothing forever would leave the check unable
to tell an old library from a broken one. The grace period ends at the
release after the one that introduced the check, so a library has one
release to declare itself.

## The crate

The ABI is a crate of its own, `x0k-edge-abi`, beside `x0k-journal`. An
edge library says what it exports by depending on this crate and nothing
else: it does not link an evaluator to answer a request. A host that binds
edge libraries depends on it from the other side. `x0k-vm-host` is such a
host and re-exports the crate as `x0k_vm_host::edge_abi`. The conformance
binary and its fixtures are built by `x0k-vm-host`, whose `vm_host` they
also test.

The crate also holds the two adapters between an edge library and the
runtime contract (`x0k:implementation/platform/runtime-library`), so it
depends on the contract as well; the contract depends on nothing here.

<a name="chunk-manifest"></a><sub>[`Cargo.toml`](../../crates/x0k-edge-abi/Cargo.toml) · `#manifest`</sub>

```toml {#manifest file="Cargo.toml"}
[package]
name = "x0k-edge-abi"
version = "0.1.0"
edition = { workspace = true }
license = "MIT"
description = "The edge ABI, version 1: the C entry a native edge library exports, the symbol that declares its version, its return codes and JSON envelope, the optional features (what an edge recorded, the datum codec, an open entry), and an edge library as an object behind those entries."
repository = "https://github.com/0k-dot-computer/x0k-haliwell"
readme = "../../README.md"
keywords = ["haliwell", "wasm", "wasmtime", "capabilities", "sandbox"]

[dependencies]
# A host reads a library's version symbol and open entry through it.
libloading = "0.8"
# The answer envelope is JSON.
serde_json = "1"
# The library adapters speak the runtime contract's requests and answers.
x0k-runtime-contract = { path = "../x0k-runtime-contract", version = "0.1.0" }
```

<a name="chunk-edge-abi-version"></a><sub>[`src/lib.rs`](../../crates/x0k-edge-abi/src/lib.rs) · `#edge-abi-version`</sub>

```rust {#edge-abi-version}
//! The edge ABI, version 1: what a native edge library exports, and what a
//! host binding it by tag relies on
//! (`corpora/x0k/implementation/plan-vm/edge-abi.md`).

use libloading::Library;

/// The entry every edge library exports: request bytes in; the answer
/// written to `out`, its length returned, or a negative code.
pub type CallFn = unsafe extern "C" fn(*const u8, usize, *mut u8, usize) -> i32;

/// The largest answer a bound edge may give.
pub const ANSWER_CAP: usize = 64 * 1024 * 1024;

/// The host's refusal of an entry that returned a length past the buffer it
/// was handed: no entry's own code, which are its to choose, can be it.
pub const ANSWER_PAST_CAP: i32 = i32::MIN;

/// Call `entry` with `request`, handing it `cap` bytes to answer in.
pub fn call(entry: CallFn, request: &[u8], cap: usize) -> Result<Vec<u8>, i32> {
    let mut out = vec![0u8; cap];
    // SAFETY: `entry` is an edge library's entry, which the ABI holds to
    // reading `request.len()` bytes and writing at most `out.len()`.
    let got = unsafe { entry(request.as_ptr(), request.len(), out.as_mut_ptr(), out.len()) };
    if got < 0 {
        return Err(got);
    }
    let got = got as usize;
    if got > cap {
        return Err(ANSWER_PAST_CAP);
    }
    out.truncate(got);
    Ok(out)
}

/// The edge ABI version this host speaks.
pub const EDGE_ABI_VERSION: u32 = 1;

/// The symbol an edge library exports to say which edge ABI it speaks:
/// `uint32_t x0k_edge_abi_version(void)`.
pub const EDGE_ABI_VERSION_SYMBOL: &str = "x0k_edge_abi_version";

/// The C type of [`EDGE_ABI_VERSION_SYMBOL`].
pub type AbiVersionFn = unsafe extern "C" fn() -> u32;

/// Whether a library that exports no version symbol is bound, as version 1:
/// the grace period, true through the 0.2 releases.
pub const UNDECLARED_IS_CURRENT: bool = true;

/// The release whose host refuses a library that exports no version symbol.
pub const UNDECLARED_REFUSED_FROM: &str = "0.3.0";

/// What a library says of the edge ABI it speaks.
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub enum Declared {
    /// It exports the version symbol, which answered this.
    Version(u32),
    /// It exports no version symbol.
    Undeclared,
}

/// Why a host binds no entry of a library.
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub enum AbiRefusal {
    /// The library speaks another version of the edge ABI.
    Mismatch { found: u32 },
    /// The library says nothing, and the grace period is over.
    Undeclared,
}

impl std::fmt::Display for AbiRefusal {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        match self {
            Self::Mismatch { found } => write!(f, "exports {EDGE_ABI_VERSION_SYMBOL} {found}, and this host \
                speaks edge ABI {EDGE_ABI_VERSION}"),
            Self::Undeclared => write!(f, "exports no {EDGE_ABI_VERSION_SYMBOL}, which edge ABI \
                {EDGE_ABI_VERSION} requires from x0k-plan {UNDECLARED_REFUSED_FROM}"),
        }
    }
}

impl std::error::Error for AbiRefusal {}

/// The version `library` declares.
///
/// # Safety
/// Calls the library's version symbol, if it exports one, as an
/// [`AbiVersionFn`]; the library stays loaded for the call.
pub unsafe fn declared(library: &Library) -> Declared {
    // SAFETY: the caller's, above.
    match unsafe { library.get::<AbiVersionFn>(EDGE_ABI_VERSION_SYMBOL.as_bytes()) } {
        // SAFETY: the edge ABI fixes the symbol's type.
        Ok(version) => Declared::Version(unsafe { version() }),
        Err(_) => Declared::Undeclared,
    }
}

/// Whether a host speaking [`EDGE_ABI_VERSION`] binds an entry of a library
/// that declared `declared`.
pub fn admit(declared: Declared) -> Result<Declared, AbiRefusal> {
    match declared {
        Declared::Version(EDGE_ABI_VERSION) => Ok(declared),
        Declared::Version(found) => Err(AbiRefusal::Mismatch { found }),
        Declared::Undeclared if UNDECLARED_IS_CURRENT => Ok(declared),
        Declared::Undeclared => Err(AbiRefusal::Undeclared),
    }
}
```

The codes are named once, here, and a host's refusal of a call names the
code it heard by them:

<a name="chunk-edge-abi-codes"></a><sub>[`src/lib.rs`](../../crates/x0k-edge-abi/src/lib.rs) · `#edge-abi-codes`</sub>

```rust {#edge-abi-codes}
/// The answer does not fit the buffer the host handed over.
pub const OUT_TOO_SMALL: i32 = -1;
/// `request` is null though its length is not zero; a host never passes it.
pub const NULL_REQUEST: i32 = -2;
/// `out` is null though its capacity is not zero; a host never passes it.
pub const NULL_OUT: i32 = -3;
/// The answer is longer than an `i32` can report.
pub const ANSWER_TOO_LONG: i32 = -6;
/// The entry's own code panicked, and it caught the panic; nothing was
/// written. No refusal of the call: the host fails as its own code would.
pub const PANICKED: i32 = -7;
/// The last code the ABI reserves: the codes from -1 down to this one are
/// the ABI's to name, and an edge's own refusals lie below it.
pub const LAST_RESERVED: i32 = -15;

/// What `code`, returned by an entry, says.
pub fn code_name(code: i32) -> &'static str {
    match code {
        0.. => "an answer's length",
        OUT_TOO_SMALL => "out-too-small",
        NULL_REQUEST => "null-request",
        NULL_OUT => "null-out",
        ANSWER_TOO_LONG => "answer-too-long",
        PANICKED => "panicked",
        LAST_RESERVED..=-1 => "reserved by the edge ABI",
        ANSWER_PAST_CAP => "answer-past-cap, the host's own",
        _ => "the edge's own refusal",
    }
}
```

The envelope is read the same way wherever it is checked:

<a name="chunk-edge-abi-envelope"></a><sub>[`src/lib.rs`](../../crates/x0k-edge-abi/src/lib.rs) · `#edge-abi-envelope`</sub>

```rust {#edge-abi-envelope}
/// What an answer's envelope says.
#[derive(Clone, Debug, PartialEq, Eq)]
pub enum Envelope {
    /// `{"ok": true, ...}`: the operation answered.
    Answered,
    /// `{"ok": false, "error": <text>, ...}`: it refused, saying why.
    Refused(String),
}

/// Read `answer` as the edge ABI's envelope, or say how it is not one.
pub fn envelope(answer: &[u8]) -> Result<Envelope, String> {
    fields(answer).map(|(envelope, _)| envelope)
}

/// The fields of a JSON object.
type Fields = serde_json::Map<String, serde_json::Value>;

/// What `answer`'s envelope says, and every field it carries.
fn fields(answer: &[u8]) -> Result<(Envelope, Fields), String> {
    use serde_json::Value as J;
    let text = std::str::from_utf8(answer).map_err(|error| format!("the answer is not UTF-8: {error}"))?;
    let value: J = serde_json::from_str(text).map_err(|error| format!("the answer is not one JSON text: {error}"))?;
    let J::Object(object) = value else { return Err("the answer is not a JSON object".into()) };
    if object.get("recorded").is_some_and(|recorded| !recorded.is_object()) {
        return Err(NOT_RECORDED.into());
    }
    let envelope = match (object.get("ok"), object.get("error")) {
        (Some(J::Bool(true)), _) => Envelope::Answered,
        (Some(J::Bool(false)), Some(J::String(error))) => Envelope::Refused(error.clone()),
        (Some(J::Bool(false)), _) => return Err("the answer says \"ok\": false with no \"error\" text".into()),
        _ => return Err("the answer has no boolean \"ok\"".into()),
    };
    Ok((envelope, object))
}

/// How a `recorded` field that is not an object is refused.
const NOT_RECORDED: &str = "the answer's \"recorded\" is not a JSON object";
```

The optional features are read and performed here, for both loaders and
the conformance test:

<a name="chunk-edge-abi-optional"></a><sub>[`src/lib.rs`](../../crates/x0k-edge-abi/src/lib.rs) · `#edge-abi-optional`</sub>

```rust {#edge-abi-optional}
/// The symbol an edge library may export to be handed the run context
/// before its first call: `int32_t x0k_edge_open(const uint8_t *, size_t)`.
pub const EDGE_OPEN_SYMBOL: &str = "x0k_edge_open";

/// The C type of [`EDGE_OPEN_SYMBOL`].
pub type OpenFn = unsafe extern "C" fn(*const u8, usize) -> i32;

/// How a binding's request and answer cross.
#[derive(Clone, Copy, Debug, Default, PartialEq, Eq)]
pub enum Codec {
    /// The request is a Nat's little-endian bytes, and so is the answer.
    #[default]
    Bytes,
    /// The request is the argument's value table as JSON, and the answer's
    /// envelope carries the value the method hears under `value`.
    Datum,
    /// The request is the argument as plain JSON, and the answer's envelope
    /// carries plain JSON under `value`; the method's side of both is
    /// `Core.Json` data.
    Json,
}

impl Codec {
    /// The name a binding declares this codec by.
    pub fn name(self) -> &'static str {
        match self {
            Codec::Bytes => "bytes",
            Codec::Datum => "datum",
            Codec::Json => "json",
        }
    }
}

impl std::str::FromStr for Codec {
    type Err = String;

    fn from_str(name: &str) -> Result<Self, String> {
        match name {
            "bytes" => Ok(Codec::Bytes),
            "datum" => Ok(Codec::Datum),
            "json" => Ok(Codec::Json),
            other => Err(format!("no edge codec is named {other:?}; a binding declares bytes, datum or json")),
        }
    }
}

/// The fields an edge recorded beside its answer.
pub type Recorded = Fields;

/// What a bytes answer says to record beside it: its `recorded` object, if
/// it is a JSON object that carries one. Any other answer records nothing,
/// and is the method's to read.
pub fn recorded(answer: &[u8]) -> Result<Option<Recorded>, String> {
    use serde_json::Value as J;
    const FIELD: &[u8] = b"\"recorded\"";
    // Most answers carry no such field, and are not parsed to learn it.
    if !answer.windows(FIELD.len()).any(|window| window == FIELD) {
        return Ok(None);
    }
    match serde_json::from_slice::<J>(answer) {
        Ok(J::Object(mut fields)) => match fields.remove("recorded") {
            None => Ok(None),
            Some(J::Object(recorded)) => Ok(Some(recorded)),
            Some(_) => Err(NOT_RECORDED.into()),
        },
        _ => Ok(None),
    }
}

/// What a datum answer says.
#[derive(Clone, Debug, PartialEq)]
pub enum Heard {
    /// `{"ok": true, "value": <value table>, ...}`: the value the method
    /// hears, and what the edge recorded beside it.
    Answered { value: serde_json::Value, recorded: Option<Recorded> },
    /// `{"ok": false, "error": <text>}`: the edge refused the effect.
    Refused(String),
}

/// Read `answer` as a datum binding's envelope, or say how it is not one.
/// Whether `value` is a value table is its loader's to say.
pub fn heard(answer: &[u8]) -> Result<Heard, String> {
    let (envelope, mut fields) = fields(answer)?;
    if let Envelope::Refused(error) = envelope {
        return Ok(Heard::Refused(error));
    }
    let value = fields.remove("value").ok_or("the answer says \"ok\": true with no \"value\"")?;
    let recorded = match fields.remove("recorded") {
        Some(serde_json::Value::Object(recorded)) => Some(recorded),
        _ => None,
    };
    Ok(Heard::Answered { value, recorded })
}

/// What `answer`'s envelope says, with every field it carries: for a host
/// role whose answer names fields of its own beside `ok`
/// (`x0k:implementation/plan-vm/vm-host`, "Roles a library performs").
pub fn envelope_fields(answer: &[u8]) -> Result<(Envelope, Recorded), String> {
    fields(answer)
}

/// Why a host binds no entry of a library that exports [`EDGE_OPEN_SYMBOL`].
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub enum OpenRefusal {
    /// The library's open answered this code, not `0`.
    Refused { code: i32 },
    /// The library is open in this process under another context.
    Context,
}

impl std::fmt::Display for OpenRefusal {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        match self {
            Self::Refused { code } => write!(f, "refused {EDGE_OPEN_SYMBOL} with code {code}"),
            Self::Context => write!(f, "was opened with another context in this process, and \
                {EDGE_OPEN_SYMBOL} is called once"),
        }
    }
}

impl std::error::Error for OpenRefusal {}

/// What [`open`] found.
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub enum Opened {
    /// The library exports no open entry and needs no context.
    NoEntry,
    /// This call opened it.
    Now,
    /// An earlier call opened it, under this context or with this call
    /// offering none.
    Before,
}

/// Each open entry this process called, by its address: the context it was
/// handed and the code it answered.
static OPENED: std::sync::Mutex<std::collections::BTreeMap<usize, (Vec<u8>, i32)>> =
    std::sync::Mutex::new(std::collections::BTreeMap::new());

/// Open `library` with `context` unless this process already has: its open
/// entry is called at most once, and no other open runs beside it.
///
/// # Safety
/// Calls the library's open entry, if it exports one, as an [`OpenFn`]. The
/// library must stay loaded for the life of the process once opened: its
/// entry's address is how a later binding knows it.
pub unsafe fn open(library: &Library, context: &[u8]) -> Result<Opened, OpenRefusal> {
    // SAFETY: the caller's, above.
    let Ok(entry) = (unsafe { library.get::<OpenFn>(EDGE_OPEN_SYMBOL.as_bytes()) }) else {
        return Ok(Opened::NoEntry);
    };
    let entry: OpenFn = *entry;
    let mut opened = OPENED.lock().unwrap_or_else(std::sync::PoisonError::into_inner);
    if let Some((with, code)) = opened.get(&(entry as usize)) {
        return match *code {
            0 if context.is_empty() || with == context => Ok(Opened::Before),
            0 => Err(OpenRefusal::Context),
            code => Err(OpenRefusal::Refused { code }),
        };
    }
    // SAFETY: the edge ABI fixes the entry's type; the context outlives the call.
    let code = unsafe { entry(context.as_ptr(), context.len()) };
    opened.insert(entry as usize, (context.to_vec(), code));
    if code == 0 { Ok(Opened::Now) } else { Err(OpenRefusal::Refused { code }) }
}
```

<a name="chunk-edge-abi-unit-tests"></a><sub>[`src/lib.rs`](../../crates/x0k-edge-abi/src/lib.rs) · `#edge-abi-unit-tests`</sub>

```rust {#edge-abi-unit-tests}
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn a_host_binds_its_own_version_and_refuses_another_by_name() {
        assert_eq!(admit(Declared::Version(EDGE_ABI_VERSION)), Ok(Declared::Version(1)));
        let refusal = admit(Declared::Version(2)).unwrap_err();
        assert_eq!(refusal, AbiRefusal::Mismatch { found: 2 });
        assert_eq!(refusal.to_string(), "exports x0k_edge_abi_version 2, and this host speaks edge ABI 1");
        assert_eq!(admit(Declared::Undeclared).is_ok(), UNDECLARED_IS_CURRENT,
            "an undeclared library is bound exactly while the grace period lasts");
        assert!(AbiRefusal::Undeclared.to_string().contains("from x0k-plan 0.3.0"));
    }

    #[test]
    fn every_code_an_entry_can_return_has_a_name() {
        let named = [(0, "an answer's length"), (-1, "out-too-small"), (-2, "null-request"),
            (-3, "null-out"), (-4, "reserved by the edge ABI"), (-6, "answer-too-long"), (-7, "panicked"),
            (-8, "reserved by the edge ABI"), (-15, "reserved by the edge ABI"), (-16, "the edge's own refusal"),
            (-99, "the edge's own refusal"), (i32::MIN, "answer-past-cap, the host's own")];
        for (code, name) in named {
            assert_eq!(code_name(code), name, "{code}");
        }
    }

    #[test]
    fn an_envelope_says_ok_or_why_not() {
        assert_eq!(envelope(br#"{"ok":true,"result":1}"#), Ok(Envelope::Answered));
        assert_eq!(envelope(br#"{"ok":false,"error":"no"}"#), Ok(Envelope::Refused("no".into())));
        for broken in [&b"refused"[..], br#"{"ok":false}"#, br#"{"ok":"yes"}"#, b"[true]",
            b"{\"ok\":true}\0", b"\xff", b""] {
            assert!(envelope(broken).is_err(), "{}", String::from_utf8_lossy(broken));
        }
    }

    #[test]
    fn a_bytes_answer_records_its_recorded_object_and_nothing_else() {
        let lifted = recorded(br#"{"ok":true,"result":1,"recorded":{"result_refs":["r1"]}}"#).unwrap().unwrap();
        assert_eq!(serde_json::Value::Object(lifted), serde_json::json!({"result_refs": ["r1"]}));
        for silent in [&br#"{"ok":true}"#[..], br#"{"ok":true,"result":{"recorded":{"a":1}}}"#,
            br#"["recorded"]"#, br#"the word "recorded" in text"#, b""] {
            assert_eq!(recorded(silent), Ok(None), "{}", String::from_utf8_lossy(silent));
        }
        let refusal = recorded(br#"{"ok":true,"recorded":[1]}"#).unwrap_err();
        assert_eq!(refusal, "the answer's \"recorded\" is not a JSON object");
        assert_eq!(envelope(br#"{"ok":true,"recorded":7}"#).unwrap_err(), refusal);
    }

    #[test]
    fn a_datum_answer_carries_its_value_or_refuses_by_its_error() {
        let table = serde_json::json!({"root": 0, "table": [["n", "8"]]});
        let answered = format!(r#"{{"ok":true,"value":{table},"recorded":{{"heard":true}}}}"#);
        let Heard::Answered { value, recorded } = heard(answered.as_bytes()).unwrap() else { panic!("answered") };
        assert_eq!(value, table);
        assert_eq!(recorded.unwrap()["heard"], true);
        assert_eq!(heard(br#"{"ok":false,"error":"no"}"#), Ok(Heard::Refused("no".into())));
        assert_eq!(heard(br#"{"ok":true}"#).unwrap_err(), "the answer says \"ok\": true with no \"value\"");
        assert!(heard(b"7").is_err());
    }

    /// A panic in an object behind its shim is `panicked` with nothing
    /// written; a refusal the object answers is still written as an answer.
    #[test]
    fn a_panic_behind_the_shim_is_panicked_and_writes_nothing() {
        struct Panics;
        impl RoleLibrary for Panics {
            fn call(&self, entry: &str, _: &[u8]) -> Result<Vec<u8>, i32> {
                match entry {
                    "panics" => panic!("a deliberate panic in the object"),
                    _ => Ok(br#"{"ok":false,"error":"no"}"#.to_vec()),
                }
            }
        }
        let mut out = [0xA5u8; 64];
        // SAFETY: the request and the buffer outlive the call, at the lengths handed.
        let code = unsafe { answer_c(&Panics, "panics", b"{}".as_ptr(), 2, out.as_mut_ptr(), out.len()) };
        assert_eq!((code, code_name(code)), (PANICKED, "panicked"));
        assert!(out.iter().all(|byte| *byte == 0xA5), "nothing is written");
        // SAFETY: as above.
        let written = unsafe { answer_c(&Panics, "refuses", b"{}".as_ptr(), 2, out.as_mut_ptr(), out.len()) };
        assert_eq!(&out[..usize::try_from(written).unwrap()], br#"{"ok":false,"error":"no"}"#);
    }

    /// A library that exports none of the position entries is called
    /// through its entry, cannot stop a call and cannot say whether one
    /// happened.
    #[test]
    fn a_library_without_the_position_entries_is_the_poorer_form() {
        struct Plain;
        impl RoleLibrary for Plain {
            fn call(&self, _: &str, request: &[u8]) -> Result<Vec<u8>, i32> {
                Ok(request.to_vec())
            }
        }
        let (entry, mut out) = (b"send", [0u8; 64]);
        // SAFETY: the entry, the request and the buffer outlive each call, at the lengths handed.
        let written = unsafe { call_at_c(&Plain, entry.as_ptr(), entry.len(), 3, b"{}".as_ptr(), 2, out.as_mut_ptr(), out.len()) };
        assert_eq!(&out[..usize::try_from(written).unwrap()], b"{}", "the entry itself answers");
        // SAFETY: as above.
        let written = unsafe { probe_c(&Plain, entry.as_ptr(), entry.len(), 3, b"{}".as_ptr(), 2, out.as_mut_ptr(), out.len()) };
        assert_eq!(&out[..usize::try_from(written).unwrap()], UNKNOWABLE);
        // SAFETY: as above.
        assert_eq!(unsafe { cancel_c(&Plain, entry.as_ptr(), entry.len(), 3) }, 0);
    }

    /// A library states its grant's scopes and an entry's places through
    /// the shims, under the entry's buffer rule; one that states nothing
    /// writes `{}` for each.
    #[test]
    fn a_library_states_its_scopes_and_places_or_nothing() {
        struct Plain;
        impl RoleLibrary for Plain {
            fn call(&self, _: &str, _: &[u8]) -> Result<Vec<u8>, i32> {
                Ok(Vec::new())
            }
        }
        const SCOPES: &[u8] = br#"{"/service/log":{"stream":["drive-7"]}}"#;
        const PLACES: &[u8] = br#"{"stream":[{"text":{"path":["stream"],"prefix":""}}]}"#;
        struct Stated;
        impl RoleLibrary for Stated {
            fn call(&self, _: &str, _: &[u8]) -> Result<Vec<u8>, i32> {
                Ok(Vec::new())
            }
            fn scopes(&self) -> Result<Vec<u8>, i32> {
                Ok(SCOPES.to_vec())
            }
            fn places(&self, entry: &str) -> Result<Vec<u8>, i32> {
                Ok(if entry == "log/append" { PLACES } else { UNSTATED }.to_vec())
            }
        }
        let (entry, other, mut out) = (b"log/append", b"log/read", [0u8; 64]);
        let mut stated = |library: &dyn RoleLibrary, places: Option<&[u8]>, cap: usize| -> Result<Vec<u8>, i32> {
            // SAFETY: the entry and the buffer outlive the call, and `cap` is within the buffer.
            let code = unsafe {
                match places {
                    None => scopes_c(library, out.as_mut_ptr(), cap),
                    Some(entry) => places_c(library, entry.as_ptr(), entry.len(), out.as_mut_ptr(), cap),
                }
            };
            usize::try_from(code).map(|written| out[..written].to_vec()).map_err(|_| code)
        };
        assert_eq!(stated(&Plain, None, 64), Ok(UNSTATED.to_vec()), "a library with no grant states no scopes");
        assert_eq!(stated(&Plain, Some(&entry[..]), 64), Ok(UNSTATED.to_vec()), "and no places");
        assert_eq!(stated(&Stated, None, 64), Ok(SCOPES.to_vec()));
        assert_eq!(stated(&Stated, Some(&entry[..]), 64), Ok(PLACES.to_vec()));
        assert_eq!(stated(&Stated, Some(&other[..]), 64), Ok(UNSTATED.to_vec()), "places are stated per entry");
        assert_eq!(stated(&Stated, None, 8), Err(OUT_TOO_SMALL), "a statement keeps the entry's buffer rule");
    }

    #[test]
    fn a_codec_is_declared_by_its_name() {
        assert_eq!("datum".parse(), Ok(Codec::Datum));
        assert_eq!("bytes".parse(), Ok(Codec::Bytes));
        assert_eq!(Codec::default(), Codec::Bytes, "a binding that names no codec declares bytes");
        assert_eq!("json".parse(), Ok(Codec::Json));
        assert_eq!(Codec::Datum.name(), "datum");
        assert_eq!(Codec::Json.name(), "json");
        assert!("yaml".parse::<Codec>().unwrap_err().contains("declares bytes, datum or json"));
    }
}
```

## A library as an object

A library written in Rust can be written once, as an object, and bound two
ways. `RoleLibrary` is the object: each entry by name, answering the bytes
the C entry would write, or the negative code it would return, and the open
entry's code for a run context. A host links the object into its own
process and binds it there (`x0k:implementation/plan-vm/vm-host`, "A
library linked into the host"); the library's cdylib is the same object
under a thin shim, each exported entry one call to [`answer_c`] and the
open one call to [`open_c`]. Both bindings hear the same bytes, so a
binding moved from one to the other changes no answer and no row.

The shim is where the C contract is kept for the object: a null buffer with
a length is refused by its code, an answer that does not fit is
`out-too-small` with nothing written, and a panic in the object is
`panicked` with nothing written, or in the open entry `-16`, the first of
the edge's own codes, rather than unwinding across the boundary (Panics and
aborts, above). A host that links the object calls it without the shim, so
a panic there unwinds into the host's loop as it is.

<a name="chunk-edge-abi-object"></a><sub>[`src/lib.rs`](../../crates/x0k-edge-abi/src/lib.rs) · `#edge-abi-object`</sub>

```rust {#edge-abi-object}
/// An edge library as an object, bound linked into a host or behind its
/// cdylib's C entries.
pub trait RoleLibrary: Send + Sync {
    /// `entry`'s answer to `request`, as the C entry writes it, or the
    /// negative code it refuses with.
    fn call(&self, entry: &str, request: &[u8]) -> Result<Vec<u8>, i32>;

    /// The open entry's code for `context`: `0` when open. A library that
    /// needs no context keeps the default.
    fn open(&self, _context: &[u8]) -> i32 {
        0
    }

    /// `entry`'s answer to `request`, the call at `position` in its
    /// caller's cog, as `x0k_edge_call_at` writes it. A library that keeps
    /// no positions keeps the default, the entry itself.
    fn call_at(&self, entry: &str, _position: u64, request: &[u8]) -> Result<Vec<u8>, i32> {
        self.call(entry, request)
    }

    /// Stop what can still be stopped of the call of `entry` at
    /// `position`; the call then answers how far it got. A library that
    /// cannot stop a call keeps the default, and the call runs to its
    /// answer.
    fn cancel(&self, _entry: &str, _position: u64) {}

    /// What the world shows of the call of `entry` at `position` on
    /// `request`, which began and has no recorded answer: the probe
    /// envelope `x0k_edge_probe` writes. A library with no probe keeps the
    /// default, which cannot say.
    fn probe(&self, _entry: &str, _position: u64, _request: &[u8]) -> Result<Vec<u8>, i32> {
        Ok(UNKNOWABLE.to_vec())
    }

    /// The argument scopes this library's grant holds every request to, as
    /// `x0k_edge_scopes` writes them. A library that holds no grant of its
    /// own keeps the default, which states none.
    fn scopes(&self) -> Result<Vec<u8>, i32> {
        Ok(UNSTATED.to_vec())
    }

    /// Where each argument this library bounds lies in a request of
    /// `entry`, as `x0k_edge_places` writes it. A library that states no
    /// places keeps the default, and each argument lies in the request's
    /// top-level text field of its name.
    fn places(&self, _entry: &str) -> Result<Vec<u8>, i32> {
        Ok(UNSTATED.to_vec())
    }
}

/// The probe envelope of a library that cannot say whether a call
/// happened.
pub const UNKNOWABLE: &[u8] = br#"{"ok":true,"probed":"unknowable"}"#;

/// What a library that states no argument scopes, or no places for an
/// entry, writes: the empty JSON object.
pub const UNSTATED: &[u8] = b"{}";

/// The entry a library may export to be called with each call's position:
/// `int32_t x0k_edge_call_at(const uint8_t *, size_t, uint64_t, const
/// uint8_t *, size_t, uint8_t *, size_t)`.
pub const EDGE_CALL_AT_SYMBOL: &str = "x0k_edge_call_at";
/// The C type of [`EDGE_CALL_AT_SYMBOL`].
pub type CallAtFn = unsafe extern "C" fn(*const u8, usize, u64, *const u8, usize, *mut u8, usize) -> i32;
/// The entry a library may export to stop a call: `int32_t
/// x0k_edge_cancel(const uint8_t *, size_t, uint64_t)`.
pub const EDGE_CANCEL_SYMBOL: &str = "x0k_edge_cancel";
/// The C type of [`EDGE_CANCEL_SYMBOL`].
pub type CancelFn = unsafe extern "C" fn(*const u8, usize, u64) -> i32;
/// The entry a library may export to probe a call, typed as
/// [`EDGE_CALL_AT_SYMBOL`] is.
pub const EDGE_PROBE_SYMBOL: &str = "x0k_edge_probe";
/// The entry a library may export to state the argument scopes its grant
/// holds: `int32_t x0k_edge_scopes(uint8_t *, size_t)`.
pub const EDGE_SCOPES_SYMBOL: &str = "x0k_edge_scopes";
/// The C type of [`EDGE_SCOPES_SYMBOL`].
pub type ScopesFn = unsafe extern "C" fn(*mut u8, usize) -> i32;
/// The entry a library may export to state where an entry's bounded
/// arguments lie: `int32_t x0k_edge_places(const uint8_t *, size_t,
/// uint8_t *, size_t)`.
pub const EDGE_PLACES_SYMBOL: &str = "x0k_edge_places";
/// The C type of [`EDGE_PLACES_SYMBOL`].
pub type PlacesFn = unsafe extern "C" fn(*const u8, usize, *mut u8, usize) -> i32;

/// The C entry `entry` of `library`.
///
/// # Safety
/// `request` is readable for `len` bytes when `len` is not zero, and `out`
/// writable for `cap` bytes when `cap` is not zero, as the entry's contract
/// states.
pub unsafe fn answer_c(library: &dyn RoleLibrary, entry: &str, request: *const u8, len: usize, out: *mut u8,
    cap: usize) -> i32 {
    if request.is_null() && len != 0 {
        return NULL_REQUEST;
    }
    if out.is_null() && cap != 0 {
        return NULL_OUT;
    }
    // SAFETY: the caller's, above; a zero length is never read.
    let request = if len == 0 { &[][..] } else { unsafe { std::slice::from_raw_parts(request, len) } };
    let answered = std::panic::catch_unwind(std::panic::AssertUnwindSafe(|| library.call(entry, request)));
    let answer = match answered {
        Ok(Ok(answer)) => answer,
        Ok(Err(code)) => return code,
        Err(_) => return PANICKED,
    };
    let Ok(written) = i32::try_from(answer.len()) else { return ANSWER_TOO_LONG };
    if answer.len() > cap {
        return OUT_TOO_SMALL;
    }
    if !answer.is_empty() {
        // SAFETY: `out` holds `cap` writable bytes and the answer fits them.
        unsafe { std::ptr::copy_nonoverlapping(answer.as_ptr(), out, answer.len()) };
    }
    written
}

/// The entry name `entry` points at, or the code a host never passes.
///
/// # Safety
/// `entry` is readable for `len` bytes when `len` is not zero.
unsafe fn entry_c<'a>(entry: *const u8, len: usize) -> Result<&'a str, i32> {
    if entry.is_null() && len != 0 {
        return Err(NULL_REQUEST);
    }
    // SAFETY: the caller's, above; a zero length is never read.
    let bytes = if len == 0 { &[][..] } else { unsafe { std::slice::from_raw_parts(entry, len) } };
    std::str::from_utf8(bytes).map_err(|_| NULL_REQUEST)
}

/// The C entry `x0k_edge_call_at` of `library`: `answer_c` for the call
/// at `position`.
///
/// # Safety
/// As [`answer_c`], and `entry` is readable for `entry_len` bytes when
/// `entry_len` is not zero.
#[allow(clippy::too_many_arguments)]
pub unsafe fn call_at_c(library: &dyn RoleLibrary, entry: *const u8, entry_len: usize, position: u64,
    request: *const u8, len: usize, out: *mut u8, cap: usize) -> i32 {
    // SAFETY: the caller's, above.
    let entry = match unsafe { entry_c(entry, entry_len) } {
        Ok(entry) => entry,
        Err(code) => return code,
    };
    let positioned = Positioned { library, position };
    // SAFETY: the caller's, above.
    unsafe { answer_c(&positioned, entry, request, len, out, cap) }
}

/// The C entry `x0k_edge_probe` of `library`, written as `answer_c` writes.
///
/// # Safety
/// As [`call_at_c`].
#[allow(clippy::too_many_arguments)]
pub unsafe fn probe_c(library: &dyn RoleLibrary, entry: *const u8, entry_len: usize, position: u64,
    request: *const u8, len: usize, out: *mut u8, cap: usize) -> i32 {
    // SAFETY: the caller's, above.
    let entry = match unsafe { entry_c(entry, entry_len) } {
        Ok(entry) => entry,
        Err(code) => return code,
    };
    let probing = Probing { library, position };
    // SAFETY: the caller's, above.
    unsafe { answer_c(&probing, entry, request, len, out, cap) }
}

/// The C entry `x0k_edge_cancel` of `library`: `0`, or `panicked` when
/// the library's cancel panicked.
///
/// # Safety
/// `entry` is readable for `entry_len` bytes when `entry_len` is not zero.
pub unsafe fn cancel_c(library: &dyn RoleLibrary, entry: *const u8, entry_len: usize, position: u64) -> i32 {
    // SAFETY: the caller's, above.
    let entry = match unsafe { entry_c(entry, entry_len) } {
        Ok(entry) => entry,
        Err(code) => return code,
    };
    match std::panic::catch_unwind(std::panic::AssertUnwindSafe(|| library.cancel(entry, position))) {
        Ok(()) => 0,
        Err(_) => PANICKED,
    }
}

/// A library's calls at one position, as `answer_c` calls an entry.
struct Positioned<'l> {
    library: &'l dyn RoleLibrary,
    position: u64,
}

impl RoleLibrary for Positioned<'_> {
    fn call(&self, entry: &str, request: &[u8]) -> Result<Vec<u8>, i32> {
        self.library.call_at(entry, self.position, request)
    }
}

/// A library's probes at one position, as `answer_c` calls an entry.
struct Probing<'l> {
    library: &'l dyn RoleLibrary,
    position: u64,
}

impl RoleLibrary for Probing<'_> {
    fn call(&self, entry: &str, request: &[u8]) -> Result<Vec<u8>, i32> {
        self.library.probe(entry, self.position, request)
    }
}

/// The C entry `x0k_edge_scopes` of `library`, written as `answer_c`
/// writes.
///
/// # Safety
/// `out` is writable for `cap` bytes when `cap` is not zero.
pub unsafe fn scopes_c(library: &dyn RoleLibrary, out: *mut u8, cap: usize) -> i32 {
    // SAFETY: the caller's, above; the empty request is never read.
    unsafe { answer_c(&Scoping(library), EDGE_SCOPES_SYMBOL, std::ptr::null(), 0, out, cap) }
}

/// The C entry `x0k_edge_places` of `library`, written as `answer_c`
/// writes.
///
/// # Safety
/// `entry` is readable for `entry_len` bytes when `entry_len` is not zero,
/// and `out` writable for `cap` bytes when `cap` is not zero.
pub unsafe fn places_c(library: &dyn RoleLibrary, entry: *const u8, entry_len: usize, out: *mut u8,
    cap: usize) -> i32 {
    // SAFETY: the caller's, above.
    let entry = match unsafe { entry_c(entry, entry_len) } {
        Ok(entry) => entry,
        Err(code) => return code,
    };
    // SAFETY: the caller's, above; the empty request is never read.
    unsafe { answer_c(&Placing(library), entry, std::ptr::null(), 0, out, cap) }
}

/// A library's statement of its scopes, as `answer_c` calls an entry.
struct Scoping<'l>(&'l dyn RoleLibrary);

impl RoleLibrary for Scoping<'_> {
    fn call(&self, _: &str, _: &[u8]) -> Result<Vec<u8>, i32> {
        self.0.scopes()
    }
}

/// A library's statement of an entry's places, as `answer_c` calls an
/// entry.
struct Placing<'l>(&'l dyn RoleLibrary);

impl RoleLibrary for Placing<'_> {
    fn call(&self, entry: &str, _: &[u8]) -> Result<Vec<u8>, i32> {
        self.0.places(entry)
    }
}

/// The open entry of `library`.
///
/// # Safety
/// `context` is readable for `len` bytes when `len` is not zero.
pub unsafe fn open_c(library: &dyn RoleLibrary, context: *const u8, len: usize) -> i32 {
    if context.is_null() && len != 0 {
        return NULL_REQUEST;
    }
    // SAFETY: the caller's, above; a zero length is never read.
    let context = if len == 0 { &[][..] } else { unsafe { std::slice::from_raw_parts(context, len) } };
    std::panic::catch_unwind(std::panic::AssertUnwindSafe(|| library.open(context))).unwrap_or(-16)
}
```

The adapters between a library and the runtime contract are a module of
this crate, written in their own chapter
(`x0k:implementation/platform/runtime-library`).

<a name="chunk-edge-abi-library-module"></a><sub>[`src/lib.rs`](../../crates/x0k-edge-abi/src/lib.rs) · `#edge-abi-library-module`</sub>

```rust {#edge-abi-library-module}
pub mod library;
```

## The tag registry

A method names its effects; the compiler gives each a tag; a host binds
each by name. Four rules hold between them, each refused by name:

1. **A tag names one operation.** A `compile` answers the method's
   `op_tags`, its operation names and the tag each yields under. Two
   operations under one tag would be one boundary the host cannot tell
   apart, so `vm_host` refuses the compile by both names
   (`… declares effects "rest" and "wake" under one tag 1`). Until
   2026-10-05 the later of the two silently replaced the earlier.
2. **An operation binds once.** In the `vm_host` process an operation is
   bound by exactly one of `--edge <op>=<library>:<entry>[:<codec>][:<class>]`,
   `--input`, `--clock` and `--pause`; naming it again refuses the run by
   both flags before anything is opened
   (`--pause rest: "rest" is already bound by --edge; an operation binds once`).
   Until 2026-10-05 the later binding silently replaced the earlier. An
   embedding host building a `VmHost` in Rust may still rebind with
   `bind`; that API is the library's, which `plan-vm-public-surface` does
   not promise.
3. **Every declared operation is bound before anything runs.** An
   operation the method declares and nothing binds refuses the run at
   boot (`… declares effect "hear", which no edge binds`). An operation
   bound and never declared is never called and not refused: a host may
   bind more than one method uses.
4. **An undeclared tag is refused when it is yielded.** A method that
   yields a tag its compile did not answer is refused
   (`the method yielded effect tag 9, which it does not declare`).

The binding names the entry; nothing derives a symbol from a tag or an
operation name. A binding whose library exports no such entry refuses the
effect by name when it is first performed (`… exports no fetch_call`),
and the conformance test below checks every entry a library's tags name
before any host binds it.

## Changing the ABI

The version is one integer, and it moves when a change is one an existing
edge or host cannot ignore: the entry's type, a buffer rule, a code's
meaning, or the envelope. Naming a reserved code, or adding a field to
the envelope, does not move it, and neither does a feature an edge opts
into and a host may not know: `recorded` is a field a host that does not
know it carries untouched, a codec is declared by the binding and changes
nothing for an entry bound without one, `x0k_edge_open` is an export a
library that needs no context never has, the position entries are
exports a library that keeps no positions never has, called by a host
only when it finds them, and the scopes and places entries are exports a
library that holds no grant of its own never has, read by a host as `{}`
when it does not find them. A host speaks exactly one
version, and a change that moves it is a major release of x0k-plan
(`plan-vm-public-surface`, Consequences).

| version | what it is |
|---|---|
| 0 | the entry and its buffer rule, with no version symbol and no codes named; read as 1 through 0.2, refused from 0.3.0 |
| 1 | `x0k_edge_abi_version`; the named codes; the JSON envelope; no unwind or abort; concurrent calls; never unloaded |
| 1, optional | `recorded` in the envelope; the datum and json codecs, declared by the binding; `x0k_edge_open` and the run context; `x0k_edge_call_at`, `x0k_edge_cancel` and `x0k_edge_probe`; `x0k_edge_scopes` and `x0k_edge_places` |

## The conformance test

`edge_conformance` checks one library against version 1. It takes the
library's path and its tags, each as the entry it binds and the codec it
is bound under, the way a host would bind them:

```text
edge_conformance [--codec <codec>] [--context <json>] <library> <tag>=<entry>[:<codec>]...
```

A tag that names no codec is checked under `--codec`, which is `bytes`
unless said. `--context` is the run context the library's open entry is
handed, as `vm_host --context` hands it; without it the entry is handed
none.

It prints one line per check, `ok`, `grace` or `FAIL`, then a count, and
exits 0 when nothing failed, 1 when something did, and 2 when it was not
asked properly. Each check runs in a process of its own, the harness
calling itself, so an entry that aborts, crashes or exits fails its check
by name instead of ending the test (and leaves no core file), and one
that hangs fails after a minute.

The probe is a request no operation can read, JSON cut off inside its
first object. It cannot perform anything, so the test runs against any
edge without its operation's world: an edge that dials a daemon refuses
the probe before dialing. The checks:

| check | once per | passes when |
|---|---|---|
| `tags` | declaration | each tag is named once and binds an entry |
| `abi-version` | library | the library declares version 1 (`grace` when it declares nothing, through 0.2) |
| `open` | library | the library exports no `x0k_edge_open`, or its open answers `0` to the context |
| `exported` | tag | the library exports the entry |
| `answers` | tag | the probe, with the host's 64 MiB buffer, is answered `{"ok": false, "error": …}`, within the buffer and nothing past it |
| `empty-request` | tag | the empty request is answered the same way |
| `out-too-small` | tag | 0- and 1-byte buffers are refused `-1`, with nothing written past them |
| `repeated` | tag | 64 calls in a row are each answered the same way |
| `concurrent` | tag | 128 calls from 8 threads released at once are each answered the same way |
| `not-a-datum` | datum tag | a request that is JSON and no value table is answered `{"ok": false, "error": …}` |

A library whose open refuses is put to no further check: no host would
bind an entry of it. Every check's process opens the library before it
calls an entry, as a host does. The probes are the same under every codec,
since a request no operation can read is refused in the envelope whichever
way a readable one would cross; the datum codec adds the one probe that
tells an entry that reads value tables from one that takes any JSON for
one.

Every call is handed a buffer with 64 guard bytes past what it was told,
and a call that touches them, or returns a length past its buffer, fails
whatever check made it. A check that ends its process fails as
`the call ended its process (…)`, which is how an abort, a panic under
`panic = "abort"` or an unwind across the boundary shows.

A panic the probe reaches, caught as the ABI asks, fails the check that
reached it by its code: `refused with code -7 (panicked)`. An entry that
answered it `{"ok": false}` instead would pass, and its host would hand
the method a refusal of a request it never refused.

What it cannot check, it does not claim. A panic the probe does not
reach, an operation that answers its real requests outside the envelope,
or a thread that outlives its call, are the edge's own tests' to find.

<a name="chunk-conformance-head"></a><sub>`../../quarantine/x0k-vm-host/src/bin/edge_conformance.rs` · `#conformance-head`</sub>

```rust {#conformance-head file="../../quarantine/x0k-vm-host/src/bin/edge_conformance.rs"}
//! edge_conformance: check one edge library against the edge ABI
//! (`corpora/x0k/implementation/plan-vm/edge-abi.md`, "The conformance test").

use std::collections::BTreeSet;
use std::io::Read;
use std::process::{Command, ExitCode, ExitStatus, Stdio};
use std::sync::Barrier;
use std::time::{Duration, Instant};

use libloading::Library;
use x0k_vm_host::edge_abi::{self, CallFn, Codec, Declared, Envelope, Opened, ANSWER_CAP, OUT_TOO_SMALL};

/// A request no operation can read: JSON cut off inside its first object.
const MALFORMED: &[u8] = br#"{"x0k_edge_conformance":"#;
/// A request that is JSON and no value table.
const NOT_A_DATUM: &[u8] = br#"{"x0k_edge_conformance":true}"#;
/// Bytes past the capacity handed over, which a call must leave as they were.
const GUARD: usize = 64;
const SENTINEL: u8 = 0xA5;
/// The capacity the empty, repeated and concurrent probes hand over.
const PROBE_CAP: usize = 1 << 20;
const REPEATS: usize = 64;
const THREADS: usize = 8;
const PER_THREAD: usize = 16;
/// How long one check may take before it fails.
const DEADLINE: Duration = Duration::from_secs(60);
/// The prefix of the line a check's process reports its verdict on.
const VERDICT: &str = "edge_conformance verdict: ";

/// The checks each exported entry is put to, in order.
const PER_TAG: [&str; 5] = ["answers", "empty-request", "out-too-small", "repeated", "concurrent"];
/// The checks an entry bound under the datum codec is put to after them.
const PER_DATUM_TAG: [&str; 1] = ["not-a-datum"];

#[derive(Clone, Copy, PartialEq, Eq)]
enum Status {
    Pass,
    Grace,
    Fail,
}

impl Status {
    fn word(self) -> &'static str {
        match self {
            Status::Pass => "ok",
            Status::Grace => "grace",
            Status::Fail => "FAIL",
        }
    }

    /// How a check's own process exits with this verdict.
    fn exit(self) -> u8 {
        match self {
            Status::Pass => 0,
            Status::Fail => 1,
            Status::Grace => 3,
        }
    }
}

fn main() -> ExitCode {
    let mut args: Vec<String> = std::env::args().skip(1).collect();
    if args.first().is_some_and(|flag| flag == "--check") {
        return one(&args[1..]);
    }
    let (mut codec, mut context) = (Codec::Bytes, String::new());
    while args.len() >= 2 && args[0].starts_with("--") {
        let (flag, value) = (args.remove(0), args.remove(0));
        match flag.as_str() {
            "--codec" => match value.parse() {
                Ok(named) => codec = named,
                Err(why) => return usage(&why),
            },
            "--context" => context = value,
            other => return usage(&format!("no flag is named {other}")),
        }
    }
    match args.split_first() {
        Some((library, tags)) if !tags.is_empty() && !library.starts_with('-') => run(library, tags, codec, &context),
        _ => usage("a library and at least one tag are required"),
    }
}

fn usage(why: &str) -> ExitCode {
    eprintln!("edge_conformance: {why}");
    eprintln!("usage: edge_conformance [--codec <codec>] [--context <json>] <library> <tag>=<entry>[:<codec>]...");
    ExitCode::from(2)
}
```

The run reads the declaration as a host's tag registry would, then puts
the library and each tag's entry to the checks, each in its own process:

<a name="chunk-conformance-run"></a><sub>`../../quarantine/x0k-vm-host/src/bin/edge_conformance.rs` · `#conformance-run`</sub>

```rust {#conformance-run file="../../quarantine/x0k-vm-host/src/bin/edge_conformance.rs"}
/// Check `library` for each declared `<tag>=<entry>[:<codec>]`, a line per
/// check; a tag that names no codec is bound under `codec`.
fn run(library: &str, declared: &[String], codec: Codec, context: &str) -> ExitCode {
    let (mut passed, mut graced, mut failed) = (0usize, 0usize, 0usize);
    let mut report = |status: Status, check: &str, subject: &str, detail: &str| {
        match status {
            Status::Pass => passed += 1,
            Status::Grace => graced += 1,
            Status::Fail => failed += 1,
        }
        println!("{:<5} {check:<13} {subject}: {detail}", status.word());
    };
    let mut seen = BTreeSet::new();
    let mut tags = Vec::new();
    for pair in declared {
        match pair.split_once('=') {
            Some((tag, bound)) if !tag.is_empty() && !bound.is_empty() => {
                let (entry, named) = match bound.split_once(':') {
                    Some((entry, name)) => (entry, name.parse::<Codec>()),
                    None => (bound, Ok(codec)),
                };
                match named {
                    Err(why) => report(Status::Fail, "tags", tag, &why),
                    Ok(_) if !seen.insert(tag) => report(Status::Fail, "tags", tag, "declared twice; a tag binds once"),
                    Ok(codec) => tags.push((tag, entry, codec)),
                }
            }
            _ => report(Status::Fail, "tags", pair, "expected <tag>=<entry>[:<codec>]"),
        }
    }
    let check = |check: &str, tag: &str, entry: &str| isolated(check, library, tag, entry, context);
    let (status, detail) = check("abi-version", "-", "-");
    report(status, "abi-version", library, &detail);
    let (opened, detail) = check("open", "-", "-");
    report(opened, "open", library, &detail);
    for (tag, entry, codec) in tags {
        if opened == Status::Fail {
            break;
        }
        let (status, detail) = check("exported", tag, entry);
        report(status, "exported", tag, &detail);
        if status == Status::Fail {
            continue;
        }
        let datum: &[&str] = if codec == Codec::Datum { &PER_DATUM_TAG } else { &[] };
        for name in PER_TAG.iter().chain(datum) {
            let (status, detail) = check(name, tag, entry);
            report(status, name, tag, &detail);
        }
    }
    println!("edge_conformance: {passed} passed, {graced} under grace, {failed} failed");
    if failed == 0 { ExitCode::SUCCESS } else { ExitCode::FAILURE }
}

/// Run `check` in a process of its own, so a call that ends its process is
/// a verdict and not the end of the test.
fn isolated(check: &str, library: &str, tag: &str, entry: &str, context: &str) -> (Status, String) {
    let exe = match std::env::current_exe() {
        Ok(exe) => exe,
        Err(error) => return (Status::Fail, format!("cannot find this harness: {error}")),
    };
    let mut child = match Command::new(exe).args(["--check", check, library, tag, entry, context])
        .stdin(Stdio::null()).stdout(Stdio::piped()).stderr(Stdio::null()).spawn() {
        Ok(child) => child,
        Err(error) => return (Status::Fail, format!("cannot start the check: {error}")),
    };
    // Read on a thread: an edge that writes to stdout must not block the
    // check on a full pipe, and one whose children hold the pipe open must
    // not block the harness.
    let mut stdout = child.stdout.take().expect("piped above");
    let (tx, said) = std::sync::mpsc::channel();
    std::thread::spawn(move || {
        let mut text = String::new();
        let _ = stdout.read_to_string(&mut text);
        let _ = tx.send(text);
    });
    let started = Instant::now();
    let status = loop {
        match child.try_wait() {
            Ok(Some(status)) => break status,
            Ok(None) if started.elapsed() < DEADLINE => std::thread::sleep(Duration::from_millis(5)),
            Ok(None) => {
                let _ = child.kill();
                let _ = child.wait();
                return (Status::Fail, format!("no answer within {} s", DEADLINE.as_secs()));
            }
            Err(error) => return (Status::Fail, format!("cannot wait for the check: {error}")),
        }
    };
    let text = said.recv_timeout(Duration::from_secs(5)).unwrap_or_default();
    let verdict = text.lines().rev().find_map(|line| line.strip_prefix(VERDICT)).map(str::to_string);
    match (status.code(), verdict) {
        (Some(0), Some(detail)) => (Status::Pass, detail),
        (Some(3), Some(detail)) => (Status::Grace, detail),
        (Some(1), Some(detail)) => (Status::Fail, detail),
        _ => (Status::Fail, ended(status)),
    }
}

fn ended(status: ExitStatus) -> String {
    format!("the call ended its process ({status})")
}
```

A check's own process loads the library, opens it with the context,
binds the entry and makes the calls the check names, then prints its
verdict and exits by it:

<a name="chunk-conformance-check"></a><sub>`../../quarantine/x0k-vm-host/src/bin/edge_conformance.rs` · `#conformance-check`</sub>

```rust {#conformance-check file="../../quarantine/x0k-vm-host/src/bin/edge_conformance.rs"}
/// One check, in this process.
fn one(args: &[String]) -> ExitCode {
    let [check, library, _tag, entry, context] = args else {
        eprintln!("usage: edge_conformance --check <check> <library> <tag> <entry> <context>");
        return ExitCode::from(2);
    };
    // An abort under test is a verdict, not a crash to keep: no core file.
    #[cfg(unix)]
    // SAFETY: lowering this process's own core limit has no other effect.
    unsafe {
        libc::setrlimit(libc::RLIMIT_CORE, &libc::rlimit { rlim_cur: 0, rlim_max: 0 });
    }
    let (status, detail) = checked(check, library, entry, context.as_bytes())
        .unwrap_or_else(|detail| (Status::Fail, detail));
    println!("{VERDICT}{detail}");
    ExitCode::from(status.exit())
}

fn checked(check: &str, library: &str, entry: &str, context: &[u8]) -> Result<(Status, String), String> {
    // SAFETY: loading runs the library's initializers; running its code is
    // what is under test, and it runs in this process alone.
    let library = unsafe { Library::new(library) }.map_err(|error| format!("does not load: {error}"))?;
    if check == "abi-version" {
        // SAFETY: the edge ABI fixes the version symbol's type.
        return Ok(match edge_abi::admit(unsafe { edge_abi::declared(&library) }) {
            Ok(Declared::Version(version)) => (Status::Pass, format!("declares edge ABI {version}")),
            Ok(Declared::Undeclared) => (Status::Grace, format!("exports no {}; bound as edge ABI {} until \
                x0k-plan {}, which refuses it", edge_abi::EDGE_ABI_VERSION_SYMBOL, edge_abi::EDGE_ABI_VERSION,
                edge_abi::UNDECLARED_REFUSED_FROM)),
            Err(refusal) => (Status::Fail, refusal.to_string()),
        });
    }
    // SAFETY: the edge ABI fixes the open entry's type, and this process,
    // which ends with its one check, never unloads the library.
    let opened = unsafe { edge_abi::open(&library, context) }.map_err(|refusal| refusal.to_string())?;
    if check == "open" {
        let handed = if context.is_empty() { "no context" } else { "the context it was handed" };
        return Ok((Status::Pass, match opened {
            Opened::NoEntry => format!("exports no {}; it is bound without a context", edge_abi::EDGE_OPEN_SYMBOL),
            Opened::Now | Opened::Before => format!("{} answers 0 to {handed}", edge_abi::EDGE_OPEN_SYMBOL),
        }));
    }
    // SAFETY: the edge ABI fixes every entry's type; whether the entry
    // honours the rest of it is what the checks below find.
    let bound: CallFn = *unsafe { library.get::<CallFn>(entry.as_bytes()) }
        .map_err(|error| format!("exports no {entry}: {error}"))?;
    let detail = match check {
        "exported" => format!("exports {entry}"),
        "answers" => format!("answers a malformed request {}", refusal(bound, MALFORMED, ANSWER_CAP)?),
        "empty-request" => format!("answers an empty request {}", refusal(bound, &[], PROBE_CAP)?),
        "out-too-small" => too_small(bound)?,
        "repeated" => repeated(bound)?,
        "concurrent" => concurrent(bound)?,
        "not-a-datum" => format!("answers a request that is no value table {}", refusal(bound, NOT_A_DATUM, PROBE_CAP)?),
        other => return Err(format!("no check is named {other}")),
    };
    Ok((Status::Pass, detail))
}

/// Call `entry` with `request`, handing it `cap` bytes and a guard past
/// them: its answer or its code, or how the call broke the buffer rule.
fn call(entry: CallFn, request: &[u8], cap: usize) -> Result<Result<Vec<u8>, i32>, String> {
    let mut out = vec![SENTINEL; cap + GUARD];
    // SAFETY: both buffers outlive the call; the entry's side is under test.
    let got = unsafe { entry(request.as_ptr(), request.len(), out.as_mut_ptr(), cap) };
    if out[cap..].iter().any(|byte| *byte != SENTINEL) {
        return Err(format!("wrote past the {cap} bytes it was handed"));
    }
    if got < 0 {
        return Ok(Err(got));
    }
    let got = got as usize;
    if got > cap {
        return Err(format!("returned a length of {got}, past the {cap} bytes it was handed"));
    }
    out.truncate(got);
    Ok(Ok(out))
}

/// The `{"ok": false}` envelope `entry` answers a request it cannot read.
fn refusal(entry: CallFn, request: &[u8], cap: usize) -> Result<String, String> {
    match call(entry, request, cap)? {
        Err(code) => Err(format!("refused with code {code} ({}) instead of answering {{\"ok\": false}}",
            edge_abi::code_name(code))),
        Ok(answer) => match edge_abi::envelope(&answer)? {
            Envelope::Refused(error) => Ok(format!("{{\"ok\": false}} ({})", clip(&error))),
            Envelope::Answered => Err("answers {\"ok\": true} to a request it cannot read".into()),
        },
    }
}

fn clip(text: &str) -> String {
    let mut clipped: String = text.chars().take(60).collect();
    if clipped.len() < text.len() {
        clipped.push_str("...");
    }
    clipped
}

/// A buffer too small for the answer is refused `-1`, nothing written past it.
fn too_small(entry: CallFn) -> Result<String, String> {
    for cap in [0, 1] {
        match call(entry, MALFORMED, cap)? {
            Err(OUT_TOO_SMALL) => {}
            Err(code) => return Err(format!("refused a {cap}-byte buffer with code {code} ({}), not \
                {OUT_TOO_SMALL} (out-too-small)", edge_abi::code_name(code))),
            Ok(answer) => return Err(format!("answered {} bytes into a {cap}-byte buffer, which no \
                envelope fits", answer.len())),
        }
    }
    Ok(format!("refuses 0- and 1-byte buffers with {OUT_TOO_SMALL} (out-too-small)"))
}

fn repeated(entry: CallFn) -> Result<String, String> {
    for round in 1..=REPEATS {
        refusal(entry, MALFORMED, PROBE_CAP).map_err(|why| format!("call {round} of {REPEATS}: {why}"))?;
    }
    Ok(format!("answers {REPEATS} calls in a row"))
}

fn concurrent(entry: CallFn) -> Result<String, String> {
    let start = Barrier::new(THREADS);
    let start = &start;
    let failures: Vec<String> = std::thread::scope(|scope| {
        let threads: Vec<_> = (0..THREADS).map(|_| scope.spawn(move || {
            start.wait();
            (0..PER_THREAD).filter_map(|_| refusal(entry, MALFORMED, PROBE_CAP).err()).collect::<Vec<_>>()
        })).collect();
        threads.into_iter()
            .flat_map(|thread| thread.join().unwrap_or_else(|_| vec!["a calling thread panicked".into()]))
            .collect()
    });
    match failures.first() {
        None => Ok(format!("answers {} calls from {THREADS} threads at once", THREADS * PER_THREAD)),
        Some(first) => Err(format!("{} of {} calls from {THREADS} threads broke the ABI; the first: {first}",
            failures.len(), THREADS * PER_THREAD)),
    }
}
```

### The fixtures

Two libraries hold the test to what it claims. The conforming one is
Alice's: one entry, `conforming_call`, answers `{"ok":true}` to `{}` and
refuses everything else in the envelope. Compiled with `-DUNDECLARED`, it
exports no version symbol, which is what an edge from before this chapter
looks like.

<a name="chunk-fixture-conforming"></a><sub>`../../quarantine/x0k-vm-host/tests/fixtures/edge-conforming.c` · `#fixture-conforming`</sub>

```c {#fixture-conforming file="../../quarantine/x0k-vm-host/tests/fixtures/edge-conforming.c"}
/* A conforming edge (edge-abi.md): its one operation accepts the request {}
   and answers {"ok":true}; anything else it is asked, it refuses in the
   envelope. Stateless, so any thread may call it at any time. */
#include <stddef.h>
#include <stdint.h>
#include <string.h>

#ifndef UNDECLARED
uint32_t x0k_edge_abi_version(void) { return 1; }
#endif

static int32_t answer(const char *body, uint8_t *out, size_t cap) {
    size_t len = strlen(body);
    if (len > cap) return -1;
    memcpy(out, body, len);
    return (int32_t)len;
}

int32_t conforming_call(const uint8_t *request, size_t len, uint8_t *out, size_t cap) {
    if (len == 2 && request[0] == '{' && request[1] == '}') return answer("{\"ok\":true}", out, cap);
    return answer("{\"ok\":false,\"error\":\"the request is not {}\"}", out, cap);
}
```

The violating one declares version 2, and each of its entries breaks one
rule and otherwise behaves:

<a name="chunk-fixture-violating"></a><sub>`../../quarantine/x0k-vm-host/tests/fixtures/edge-violating.c` · `#fixture-violating`</sub>

```c {#fixture-violating file="../../quarantine/x0k-vm-host/tests/fixtures/edge-violating.c"}
/* An edge that breaks the edge ABI (edge-abi.md) once per entry. */
#define _POSIX_C_SOURCE 200809L
#include <stdatomic.h>
#include <stddef.h>
#include <stdint.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>

static const char REFUSAL[] = "{\"ok\":false,\"error\":\"the request is not {}\"}";

/* Speaks a version this host does not. */
uint32_t x0k_edge_abi_version(void) { return 2; }

static int32_t answer(const char *body, uint8_t *out, size_t cap) {
    size_t len = strlen(body);
    if (len > cap) return -1;
    memcpy(out, body, len);
    return (int32_t)len;
}

static int is_empty_object(const uint8_t *request, size_t len) {
    return len == 2 && request[0] == '{' && request[1] == '}';
}

/* Writes its whole answer whatever buffer it was handed, and claims it. */
int32_t overflows(const uint8_t *request, size_t len, uint8_t *out, size_t cap) {
    (void)request; (void)len; (void)cap;
    memcpy(out, REFUSAL, strlen(REFUSAL));
    return (int32_t)strlen(REFUSAL);
}

/* Refuses a buffer too small with a reserved code, not -1. */
int32_t wrong_code(const uint8_t *request, size_t len, uint8_t *out, size_t cap) {
    (void)request; (void)len;
    if (strlen(REFUSAL) > cap) return -8;
    return answer(REFUSAL, out, cap);
}

/* Panics on any request it is handed, and catches the panic as the ABI
   asks: -7, panicked, nothing written. The empty request it refuses. */
int32_t panics(const uint8_t *request, size_t len, uint8_t *out, size_t cap) {
    (void)request;
    if (len == 0) return answer(REFUSAL, out, cap);
    return -7;
}

/* Refuses in text, not in the envelope. */
int32_t not_json(const uint8_t *request, size_t len, uint8_t *out, size_t cap) {
    (void)request; (void)len;
    return answer("refused", out, cap);
}

/* Claims to have performed a request it cannot read. */
int32_t accepts_garbage(const uint8_t *request, size_t len, uint8_t *out, size_t cap) {
    (void)request; (void)len;
    return answer("{\"ok\":true}", out, cap);
}

/* Ends its process on a request it cannot read, as panic = "abort" does. */
int32_t aborts(const uint8_t *request, size_t len, uint8_t *out, size_t cap) {
    if (is_empty_object(request, len)) return answer("{\"ok\":true}", out, cap);
    abort();
}

/* Refuses the empty request with a code instead of answering it. */
int32_t refuses_empty(const uint8_t *request, size_t len, uint8_t *out, size_t cap) {
    (void)request;
    if (len == 0) return -2;
    return answer(REFUSAL, out, cap);
}

/* Answers its first eight calls, then broken JSON: state that wears out. */
int32_t wears_out(const uint8_t *request, size_t len, uint8_t *out, size_t cap) {
    static atomic_int calls;
    (void)request; (void)len;
    if (atomic_fetch_add(&calls, 1) >= 8) return answer("{\"ok\":tru", out, cap);
    return answer(REFUSAL, out, cap);
}

/* Correct one call at a time; a call that overlaps another answers garbage. */
int32_t serial_only(const uint8_t *request, size_t len, uint8_t *out, size_t cap) {
    static atomic_int inside;
    (void)request; (void)len;
    if (atomic_fetch_add(&inside, 1) != 0) {
        atomic_fetch_sub(&inside, 1);
        return answer("{\"ok\":", out, cap);
    }
    struct timespec pause = {0, 1000000};
    nanosleep(&pause, NULL);
    int32_t got = answer(REFUSAL, out, cap);
    atomic_fetch_sub(&inside, 1);
    return got;
}

/* Bound under the datum codec, takes any JSON object for a value table. */
int32_t any_json(const uint8_t *request, size_t len, uint8_t *out, size_t cap) {
    if (len > 0 && request[len - 1] == '}') return answer("{\"ok\":true,\"value\":{\"root\":0,\"table\":[[\"n\",\"0\"]]}}", out, cap);
    return answer(REFUSAL, out, cap);
}
```

The third library is a conforming edge that uses each optional feature:
it keeps the context it is opened with, one entry records beside its
answer, and one speaks the datum codec. Its other entries each break one
rule a host holds an optional feature to, and compiled with
`-DREFUSES_OPEN` its open refuses every context.

<a name="chunk-fixture-optional"></a><sub>`../../quarantine/x0k-vm-host/tests/fixtures/edge-optional.c` · `#fixture-optional`</sub>

```c {#fixture-optional file="../../quarantine/x0k-vm-host/tests/fixtures/edge-optional.c"}
/* An edge that uses the edge ABI's optional features (edge-abi.md,
   "Optional features"): it is opened with the run context, it records
   beside an answer, and it speaks the datum codec. */
#include <stdatomic.h>
#include <stddef.h>
#include <stdint.h>
#include <stdio.h>
#include <string.h>

static const char REFUSAL[] = "{\"ok\":false,\"error\":\"the request is not {}\"}";
static const char NO_TABLE[] = "{\"ok\":false,\"error\":\"the request is not a value table\"}";

uint32_t x0k_edge_abi_version(void) { return 1; }

static char context[256] = "null";
static atomic_int opens;

/* Keeps the context it is handed, and refuses one too long to keep. */
int32_t x0k_edge_open(const uint8_t *bytes, size_t len) {
    atomic_fetch_add(&opens, 1);
#ifdef REFUSES_OPEN
    (void)bytes; (void)len;
    return -17;
#else
    if (len >= sizeof context) return -16;
    if (len > 0) {
        memcpy(context, bytes, len);
        context[len] = 0;
    }
    return 0;
#endif
}

static int32_t answer(const char *body, uint8_t *out, size_t cap) {
    size_t len = strlen(body);
    if (len > cap) return -1;
    memcpy(out, body, len);
    return (int32_t)len;
}

static int is_empty_object(const uint8_t *request, size_t len) {
    return len == 2 && request[0] == '{' && request[1] == '}';
}

/* A value table is a JSON object with a "table" array; this reads that much. */
static int is_table(const uint8_t *request, size_t len) {
    static const char KEY[] = "\"table\":[";
    size_t key = strlen(KEY);
    if (len < key + 2 || request[0] != '{' || request[len - 1] != '}') return 0;
    for (size_t at = 1; at + key < len; at++) {
        if (memcmp(request + at, KEY, key) == 0) return 1;
    }
    return 0;
}

/* Answers {} with the context it was opened with, and how often it was. */
int32_t context_call(const uint8_t *request, size_t len, uint8_t *out, size_t cap) {
    char body[512];
    if (!is_empty_object(request, len)) return answer(REFUSAL, out, cap);
    snprintf(body, sizeof body, "{\"ok\":true,\"context\":%s,\"opens\":%d}", context, atomic_load(&opens));
    return answer(body, out, cap);
}

/* Answers {} and records what its answer refers to. */
int32_t records(const uint8_t *request, size_t len, uint8_t *out, size_t cap) {
    if (!is_empty_object(request, len)) return answer(REFUSAL, out, cap);
    return answer("{\"ok\":true,\"result\":\"r1\",\"recorded\":{\"result_refs\":[\"r1\"]}}", out, cap);
}

/* Records a list, which is not an object. */
int32_t records_a_list(const uint8_t *request, size_t len, uint8_t *out, size_t cap) {
    if (!is_empty_object(request, len)) return answer(REFUSAL, out, cap);
    return answer("{\"ok\":true,\"recorded\":[\"r1\"]}", out, cap);
}

/* The datum codec: answers the value table it was handed, and records
   under which codec it heard it. */
int32_t echoes_datum(const uint8_t *request, size_t len, uint8_t *out, size_t cap) {
    static const char HEAD[] = "{\"ok\":true,\"recorded\":{\"codec\":\"datum\"},\"value\":";
    size_t head = strlen(HEAD);
    if (!is_table(request, len)) return answer(NO_TABLE, out, cap);
    if (head + len + 1 > cap) return -1;
    memcpy(out, HEAD, head);
    memcpy(out + head, request, len);
    out[head + len] = '}';
    return (int32_t)(head + len + 1);
}

/* The datum codec: refuses the effect, saying why. */
int32_t refuses_datum(const uint8_t *request, size_t len, uint8_t *out, size_t cap) {
    if (!is_table(request, len)) return answer(NO_TABLE, out, cap);
    return answer("{\"ok\":false,\"error\":\"nothing is held there\"}", out, cap);
}

/* The datum codec, broken: answers with no value. */
int32_t no_value(const uint8_t *request, size_t len, uint8_t *out, size_t cap) {
    if (!is_table(request, len)) return answer(NO_TABLE, out, cap);
    return answer("{\"ok\":true}", out, cap);
}

/* The datum codec, broken: answers a value that is no value table. */
int32_t not_a_table(const uint8_t *request, size_t len, uint8_t *out, size_t cap) {
    if (!is_table(request, len)) return answer(NO_TABLE, out, cap);
    return answer("{\"ok\":true,\"value\":7}", out, cap);
}
```

### What the fixtures pin

The conforming library passes every check, and passes under `grace` when
it declares nothing. Each violating entry fails the check written for it
and passes the others it does not break, so a check that failed
everything would fail this test too; the entry that panics fails `answers`
by the name `panicked`. Beside the harness, the host's side
of the contract is pinned on the same fixtures: both loaders bind the
conforming library, bind the undeclared one through the grace period, and
refuse the version-2 library by name before binding an entry; `vm_host`
refuses an operation bound twice; and a compile that answers two
operations under one tag is refused by both names.

The optional library passes every check under the codec each of its
bindings declares, `open` and `not-a-datum` among them; the violating
library's `any_json` fails `not-a-datum` and nothing else; and the build
whose open refuses fails `open` and is put to no check after it. On the
host's side: the path loader hands back what an entry recorded and
changes no byte of the answer, and refuses a `recorded` that is not an
object; a datum binding hands a constructor across and back, and refuses
`"ok": false`, a missing `value` and a value that is no table, each by
name; a library is opened once however many bindings name it, a binding
that offers another context is refused, and a refused open binds nothing,
through both loaders. In the `vm_host` process, a method whose two
operations are bound to the library hears its datum back, and the journal
holds what the edge recorded beside that answer and the context the
process was started with.

<a name="chunk-conformance-tests"></a><sub>`../../quarantine/x0k-vm-host/tests/edge_conformance.rs` · `#conformance-tests`</sub>

```rust {#conformance-tests file="../../quarantine/x0k-vm-host/tests/edge_conformance.rs"}
//! The edge ABI's conformance test against its fixtures, and the host's
//! side of the contract: the version check and the tag registry
//! (`corpora/x0k/implementation/plan-vm/edge-abi.md`).

use std::path::{Path, PathBuf};
use std::process::Command;

use num_bigint::BigUint;
use serde_json::{json, Value as J};
use x0k_journal::{ExecId, FileJournal};
use x0k_plan::codec::{decode_ctor, dump_data_table, load_table};
use x0k_vm_host::edge_abi::Codec;
use x0k_vm_host::edges;
use x0k_vm_host::host::{Program, VmHost, VmHostError, Wire};
use x0k_plan::value::{app, nat_big, nat_u};

/// The fixture `name` compiled into `dir` with `flags`, as its own file.
fn fixture(dir: &Path, name: &str, flags: &[&str]) -> PathBuf {
    let path = dir.join(format!("lib{name}{}.so", flags.concat().replace(['-', '='], "")));
    let output = Command::new("cc").args(["-shared", "-fPIC", "-pthread", "-std=c11"]).args(flags)
        .arg(format!("{}/tests/fixtures/{name}.c", env!("CARGO_MANIFEST_DIR")))
        .arg("-o").arg(&path).output().expect("fixture C compiler");
    assert!(output.status.success(), "{}", String::from_utf8_lossy(&output.stderr));
    path
}

/// The harness's lines on `library` for `tags`, and its exit code.
fn conformance(library: &Path, tags: &[&str]) -> (Option<i32>, Vec<String>) {
    conformance_with(&[], library, tags)
}

/// The same, with the harness's own `flags` before the library.
fn conformance_with(flags: &[&str], library: &Path, tags: &[&str]) -> (Option<i32>, Vec<String>) {
    let output = Command::new(env!("CARGO_BIN_EXE_edge_conformance")).args(flags).arg(library).args(tags)
        .output().unwrap();
    (output.status.code(), String::from_utf8(output.stdout).unwrap().lines().map(str::to_string).collect())
}

/// Whether `lines` hold the verdict `status` on `check` for `subject`.
fn says(lines: &[String], status: &str, check: &str, subject: &str) -> bool {
    lines.iter().any(|line| {
        let mut words = line.split_whitespace();
        words.next() == Some(status) && words.next() == Some(check)
            && words.next().is_some_and(|word| word.strip_suffix(':') == Some(subject))
    })
}

const CHECKS: [&str; 6] = ["exported", "answers", "empty-request", "out-too-small", "repeated", "concurrent"];

#[test]
fn a_conforming_edge_passes_every_check() {
    let dir = tempfile::tempdir().unwrap();
    let library = fixture(dir.path(), "edge-conforming", &[]);
    let (code, lines) = conformance(&library, &["echo=conforming_call"]);
    assert_eq!(code, Some(0), "{lines:#?}");
    assert!(says(&lines, "ok", "abi-version", library.to_str().unwrap()), "{lines:#?}");
    for check in CHECKS {
        assert!(says(&lines, "ok", check, "echo"), "{check}: {lines:#?}");
    }
    assert!(!lines.iter().any(|line| line.starts_with("FAIL")), "{lines:#?}");
}

#[test]
fn a_library_that_declares_no_version_passes_under_the_grace_period() {
    let dir = tempfile::tempdir().unwrap();
    let library = fixture(dir.path(), "edge-conforming", &["-DUNDECLARED"]);
    let (code, lines) = conformance(&library, &["echo=conforming_call"]);
    assert_eq!(code, Some(0), "{lines:#?}");
    assert!(says(&lines, "grace", "abi-version", library.to_str().unwrap()), "{lines:#?}");
    for check in CHECKS {
        assert!(says(&lines, "ok", check, "echo"), "{check}: {lines:#?}");
    }
}

#[test]
fn each_violation_fails_the_check_written_for_it_and_no_other() {
    let dir = tempfile::tempdir().unwrap();
    let library = fixture(dir.path(), "edge-violating", &[]);
    let (code, lines) = conformance(&library, &["overflows=overflows", "wrong_code=wrong_code",
        "not_json=not_json", "accepts_garbage=accepts_garbage", "aborts=aborts", "refuses_empty=refuses_empty",
        "panics=panics",
        "wears_out=wears_out", "serial_only=serial_only", "missing=no_such_entry", "aborts=not_json", "=nothing",
        "any_json=any_json:datum", "coded=not_json:cbor"]);
    assert_eq!(code, Some(1), "{lines:#?}");
    assert!(says(&lines, "ok", "open", library.to_str().unwrap()), "no open entry is no failure: {lines:#?}");
    assert!(says(&lines, "FAIL", "not-a-datum", "any_json") && says(&lines, "ok", "answers", "any_json")
        && says(&lines, "ok", "concurrent", "any_json"), "{lines:#?}");
    assert!(says(&lines, "FAIL", "tags", "coded"), "a codec no binding declares: {lines:#?}");
    assert!(!lines.iter().any(|line| line.contains("not-a-datum") && !line.contains("any_json:")),
        "only a datum binding is put to the datum probe: {lines:#?}");
    for (check, tag) in [("abi-version", library.to_str().unwrap()), ("out-too-small", "overflows"),
        ("out-too-small", "wrong_code"), ("answers", "not_json"), ("answers", "accepts_garbage"),
        ("answers", "aborts"), ("empty-request", "refuses_empty"), ("answers", "panics"), ("repeated", "wears_out"),
        ("concurrent", "serial_only"), ("exported", "missing"), ("tags", "aborts"), ("tags", "=nothing")] {
        assert!(says(&lines, "FAIL", check, tag), "{check} {tag}: {lines:#?}");
    }
    for (check, tag) in [("answers", "overflows"), ("repeated", "overflows"), ("answers", "wrong_code"),
        ("out-too-small", "not_json"), ("answers", "refuses_empty"), ("concurrent", "refuses_empty"),
        ("answers", "wears_out"), ("answers", "serial_only"), ("repeated", "serial_only"),
        ("empty-request", "panics")] {
        assert!(says(&lines, "ok", check, tag), "{check} {tag}: {lines:#?}");
    }
    let aborted = lines.iter().find(|line| line.contains("answers") && line.contains("aborts:")).unwrap();
    assert!(aborted.contains("the call ended its process"), "{aborted}");
    let panicked = lines.iter().find(|line| line.contains("answers") && line.contains("panics:")).unwrap();
    assert!(panicked.contains("refused with code -7 (panicked)"), "{panicked}");
    assert!(lines.last().unwrap().starts_with("edge_conformance: "), "{lines:#?}");
}

#[test]
fn an_edge_using_every_optional_feature_passes_under_its_declared_codecs() {
    let dir = tempfile::tempdir().unwrap();
    let library = fixture(dir.path(), "edge-optional", &[]);
    let (code, lines) = conformance_with(&["--context", r#"{"pass":"/tmp/pass"}"#], &library,
        &["told=context_call", "rec=records", "echo=echoes_datum:datum"]);
    assert_eq!(code, Some(0), "{lines:#?}");
    assert!(says(&lines, "ok", "open", library.to_str().unwrap()), "{lines:#?}");
    for tag in ["told", "rec", "echo"] {
        for check in CHECKS {
            assert!(says(&lines, "ok", check, tag), "{check} {tag}: {lines:#?}");
        }
    }
    assert!(says(&lines, "ok", "not-a-datum", "echo"), "{lines:#?}");
    assert_eq!(lines.iter().filter(|line| line.contains("not-a-datum")).count(), 1, "{lines:#?}");

    let (code, lines) = conformance_with(&["--codec", "datum"], &library, &["echo=echoes_datum", "rec=records:bytes"]);
    assert_eq!(code, Some(0), "{lines:#?}");
    assert!(says(&lines, "ok", "not-a-datum", "echo") && !says(&lines, "ok", "not-a-datum", "rec"),
        "--codec is the codec of a tag that names none: {lines:#?}");
}

#[test]
fn a_library_whose_open_refuses_fails_open_and_is_put_to_nothing_else() {
    let dir = tempfile::tempdir().unwrap();
    let library = fixture(dir.path(), "edge-optional", &["-DREFUSES_OPEN"]);
    let (code, lines) = conformance(&library, &["told=context_call"]);
    assert_eq!(code, Some(1), "{lines:#?}");
    let open = lines.iter().find(|line| line.starts_with("FAIL") && line.contains(" open ")).expect("open fails");
    assert!(open.contains("refused x0k_edge_open with code -17"), "{open}");
    assert!(!lines.iter().any(|line| line.contains("told:")), "{lines:#?}");
}

/// A request as a method hands it: the Nat of its little-endian bytes.
fn request(bytes: &[u8]) -> J {
    dump_data_table(&nat_big(BigUint::from_bytes_le(bytes))).unwrap()
}

fn answer(value: &J) -> Vec<u8> {
    let (bytes, fields) = decode_ctor(&load_table(value).unwrap()).unwrap();
    assert!(fields.is_empty());
    bytes.to_bytes_le()
}

#[test]
fn the_path_loader_refuses_another_version_by_name_before_binding() {
    let dir = tempfile::tempdir().unwrap();
    let mut edge = edges::library("echo", fixture(dir.path(), "edge-conforming", &[]), "conforming_call");
    assert_eq!(answer(&edge(&request(b"{}")).unwrap()), br#"{"ok":true}"#);
    let mut edge = edges::library("echo", fixture(dir.path(), "edge-conforming", &["-DUNDECLARED"]),
        "conforming_call");
    assert_eq!(answer(&edge(&request(b"{}")).unwrap()), br#"{"ok":true}"#,
        "an undeclared library is bound through the grace period");
    let violating = fixture(dir.path(), "edge-violating", &[]);
    let mut edge = edges::library("fetch", violating.clone(), "not_json");
    let refusal = edge(&request(b"{}")).unwrap_err().to_string();
    assert_eq!(refusal, format!("edge \"fetch\" refused: {} exports x0k_edge_abi_version 2, and this host \
        speaks edge ABI 1", violating.display()));
}

#[test]
fn the_path_loader_records_what_an_entry_recorded_and_changes_no_byte() {
    let dir = tempfile::tempdir().unwrap();
    let library = fixture(dir.path(), "edge-optional", &[]);
    let mut edge = edges::library_effect("rec", library.clone(), "records", Codec::Bytes, b"");
    let heard = edge(3, &request(b"{}")).unwrap();
    assert_eq!(answer(&heard.value), br#"{"ok":true,"result":"r1","recorded":{"result_refs":["r1"]}}"#);
    assert_eq!(J::Object(heard.recorded.unwrap()), json!({"result_refs": ["r1"]}));
    let refused = edge(4, &request(b"[]")).unwrap();
    assert!(refused.recorded.is_none(), "a refusal in the envelope records nothing");

    let mut edge = edges::library_effect("rec", library, "records_a_list", Codec::Bytes, b"");
    let refusal = edge(5, &request(b"{}")).err().expect("refused").to_string();
    assert_eq!(refusal, "edge \"rec\" refused: records_a_list answered outside the edge ABI: the answer's \
        \"recorded\" is not a JSON object");
}

#[test]
fn a_datum_binding_hands_a_constructor_across_and_hears_one_back() {
    let dir = tempfile::tempdir().unwrap();
    let library = fixture(dir.path(), "edge-optional", &[]);
    let bound = |entry: &str| edges::library_effect("held", library.clone(), entry, Codec::Datum, b"");
    let asked = dump_data_table(&app(app(nat_u(2), nat_u(7)), nat_u(9))).unwrap();
    let heard = bound("echoes_datum")(0, &asked).unwrap();
    assert_eq!(heard.value, asked, "the constructor crossed as itself");
    assert_eq!(J::Object(heard.recorded.unwrap()), json!({"codec": "datum"}));
    for (entry, why) in [
        ("refuses_datum", "refuses_datum refused: nothing is held there"),
        ("no_value", "no_value answered outside the edge ABI: the answer says \"ok\": true with no \"value\""),
        ("not_a_table", "not_a_table answered a value that is no value table: "),
    ] {
        let refusal = bound(entry)(0, &asked).err().expect("refused").to_string();
        assert!(refusal.starts_with(&format!("edge \"held\" refused: {why}")), "{refusal}");
    }
}

#[test]
fn a_library_is_opened_once_with_the_context_and_another_context_is_refused() {
    let dir = tempfile::tempdir().unwrap();
    let library = fixture(dir.path(), "edge-optional", &[]);
    let context = br#"{"pass":"/tmp/pass"}"#;
    let told = |edge: &mut dyn FnMut(u64, &J) -> Result<x0k_vm_host::host::Answer, VmHostError>| -> J {
        serde_json::from_slice(&answer(&edge(0, &request(b"{}")).unwrap().value)).unwrap()
    };
    let mut first = edges::library_effect("told", library.clone(), "context_call", Codec::Bytes, context);
    assert_eq!(told(&mut first), json!({"ok": true, "context": {"pass": "/tmp/pass"}, "opens": 1}));
    let mut same = edges::library_effect("again", library.clone(), "context_call", Codec::Bytes, context);
    let mut none = edges::library_effect("none", library.clone(), "context_call", Codec::Bytes, b"");
    for edge in [&mut same as &mut dyn FnMut(u64, &J) -> _, &mut none, &mut first] {
        assert_eq!(told(edge)["opens"], 1, "a binding that offers the same context, or none, finds it open");
    }
    let mut other = edges::library_effect("other", library.clone(), "context_call", Codec::Bytes, b"{}");
    assert_eq!(other(0, &request(b"{}")).err().expect("refused").to_string(), format!("edge \"other\" refused: {} was opened \
        with another context in this process, and x0k_edge_open is called once", library.display()));

    let refusing = fixture(dir.path(), "edge-optional", &["-DREFUSES_OPEN"]);
    let mut edge = edges::library_effect("told", refusing.clone(), "context_call", Codec::Bytes, context);
    for _ in 0..2 {
        assert_eq!(edge(0, &request(b"{}")).err().expect("refused").to_string(), format!("edge \"told\" refused: {} refused \
            x0k_edge_open with code -17", refusing.display()));
    }
}

#[cfg(target_os = "linux")]
#[test]
fn the_pinned_loader_opens_a_library_before_it_binds_an_entry() {
    use sha2::Digest;
    use x0k_vm_host::edge_abi::OpenRefusal;
    use x0k_vm_host::edges::pinned::{Artifact, Error};
    let dir = tempfile::tempdir().unwrap();
    let load = |flags: &[&str]| {
        let bytes = std::fs::read(fixture(dir.path(), "edge-optional", flags)).unwrap();
        // SAFETY: the fixture is this test's own, with the edge ABI's entry
        // and open types, and starts no thread.
        unsafe { Artifact::load_in(&dir.path().join("content"), &bytes, sha2::Sha256::digest(&bytes).into()) }
            .unwrap()
    };
    let artifact = load(&[]);
    // SAFETY: as above.
    unsafe { artifact.open(br#"{"pass":"/tmp/pass"}"#) }.unwrap();
    // SAFETY: as above.
    let call = unsafe { artifact.bind(b"context_call\0") }.unwrap();
    let told: J = serde_json::from_slice(&call.invoke(b"{}", 256).unwrap()).unwrap();
    assert_eq!(told, json!({"ok": true, "context": {"pass": "/tmp/pass"}, "opens": 1}));
    // SAFETY: as above.
    let refused = unsafe { load(&["-DREFUSES_OPEN"]).bind(b"context_call\0") }.err().expect("its open refuses");
    assert!(matches!(refused, Error::Open(OpenRefusal::Refused { code: -17 })), "{refused}");
    assert_eq!(refused.to_string(), "native artifact refused x0k_edge_open with code -17");
}

/// The checkout's Servitor cell, whose method library a compile reads.
fn servitor() -> PathBuf {
    PathBuf::from(env!("CARGO_MANIFEST_DIR")).ancestors().nth(4)
        .expect("the crate sits four levels under the checkout").join("substrate/cells/servitor")
}

/// A method that asks a datum edge to echo its argument, then asks a bytes
/// edge, with the request `{}`, what context it was opened with.
const ASKS_BOTH: &str = "\
eff Edge {
  echo : Nat -> Nat
  told : Nat -> Nat
}

let both : Nat -> Nat
  = fn start -> (
      heard <- echo start in
      context <- told 32123 in
      pure heard)
";

#[test]
fn the_vm_host_process_binds_a_codec_and_hands_the_run_context() {
    let dir = tempfile::tempdir().unwrap();
    let library = fixture(dir.path(), "edge-optional", &[]);
    let (source, journal) = (dir.path().join("both.gls"), dir.path().join("journal.jsonl"));
    std::fs::write(&source, ASKS_BOTH).unwrap();
    let vm_host = |context: &str| Command::new(env!("CARGO_BIN_EXE_vm_host"))
        .env("SERVITOR_ROOT", servitor()).env("X0K_VM_SNAPSHOTS", dir.path().join("snapshots"))
        .arg("--source").arg(&source).args(["--module", "Edge", "--entry", "both", "--execution", "both", "--arg", "7"])
        .arg("--journal").arg(&journal)
        .arg("--edge").arg(format!("echo={}:echoes_datum:datum:read-local", library.display()))
        .arg("--edge").arg(format!("told={}:context_call:read-local", library.display()))
        .args(["--context", context]).output().unwrap();

    let refused = vm_host("{not json");
    assert_eq!(refused.status.code(), Some(1));
    assert!(String::from_utf8_lossy(&refused.stderr).contains("--context is not one JSON text"),
        "{}", String::from_utf8_lossy(&refused.stderr));
    assert!(!journal.exists(), "nothing is opened before the refusal");

    let ran = vm_host(r#"{"pass":"/tmp/pass"}"#);
    assert!(ran.status.success(), "{}", String::from_utf8_lossy(&ran.stderr));
    assert_eq!(String::from_utf8(ran.stdout).unwrap(), format!("{}\n", dump_data_table(&nat_u(7)).unwrap()));
    let results: Vec<J> = FileJournal::read_existing(&journal).unwrap().into_iter()
        .filter(|row| row.row.kind == "eff_result").map(|row| serde_json::from_str(&row.row.body).unwrap()).collect();
    let [echoed, told] = &results[..] else { panic!("two answers: {results:#?}") };
    assert_eq!(echoed["codec"], "datum", "what the edge recorded lies beside its answer: {echoed}");
    assert_eq!(echoed["value"], dump_data_table(&nat_u(7)).unwrap());
    assert!(told.get("codec").is_none(), "{told}");
    let told: J = serde_json::from_slice(&answer(&told["value"])).unwrap();
    assert_eq!(told, json!({"ok": true, "context": {"pass": "/tmp/pass"}, "opens": 1}));
}

#[cfg(target_os = "linux")]
#[test]
fn the_pinned_loader_refuses_another_version_by_name_before_binding() {
    use sha2::Digest;
    use x0k_vm_host::edge_abi::AbiRefusal;
    use x0k_vm_host::edges::pinned::{Artifact, Error};
    let dir = tempfile::tempdir().unwrap();
    let load = |name: &str| {
        let bytes = std::fs::read(fixture(dir.path(), name, &[])).unwrap();
        // SAFETY: the fixtures are this test's own, with the edge ABI's
        // entry type, and start no thread.
        unsafe { Artifact::load_in(&dir.path().join("content"), &bytes, sha2::Sha256::digest(&bytes).into()) }
            .unwrap()
    };
    let conforming = load("edge-conforming");
    // SAFETY: as above.
    let call = unsafe { conforming.bind(b"conforming_call\0") }.unwrap();
    assert_eq!(call.invoke(b"{}", 64).unwrap(), br#"{"ok":true}"#);
    // SAFETY: as above.
    let refused = unsafe { load("edge-violating").bind(b"not_json\0") }.err().expect("version 2 is refused");
    assert!(matches!(refused, Error::Abi(AbiRefusal::Mismatch { found: 2 })), "{refused}");
    assert_eq!(refused.to_string(), "native artifact exports x0k_edge_abi_version 2, and this host speaks edge ABI 1");
}

#[test]
fn an_operation_bound_twice_refuses_the_run_by_both_flags() {
    let dir = tempfile::tempdir().unwrap();
    let journal = dir.path().join("journal.jsonl");
    let output = Command::new(env!("CARGO_BIN_EXE_vm_host"))
        .args(["--source", "/nonexistent/method.gls", "--module", "Rest", "--entry", "twice"])
        .arg("--journal").arg(&journal)
        .args(["--execution", "twice", "--edge", "rest=/nonexistent/librest.so:rest_call", "--pause", "rest"])
        .output().unwrap();
    assert_eq!(output.status.code(), Some(1));
    let stderr = String::from_utf8(output.stderr).unwrap();
    assert!(stderr.contains("--pause rest: \"rest\" is already bound by --edge; an operation binds once"),
        "{stderr}");
    assert!(!journal.exists(), "nothing is read or opened before the refusal");
}

/// A line whose compiles answer, in turn, what it was handed.
struct Compiles(Vec<J>);

impl Wire for Compiles {
    fn call(&mut self, request: J) -> Result<J, VmHostError> {
        assert_eq!(request["op"], "compile", "{request}");
        Ok(self.0.remove(0))
    }
}

#[test]
fn a_compile_that_answers_two_effects_under_one_tag_is_refused_by_both_names() {
    let dir = tempfile::tempdir().unwrap();
    let journal = FileJournal::open(dir.path().join("journal.jsonl")).unwrap();
    let mut wire = Compiles(vec![json!({"program": "driver", "op_tags": {}}),
        json!({"program": "method", "op_tags": {"rest": 1, "wake": 1}})]);
    let method = Program { source: "", module: "Rest", entry: "twice" };
    let refused = VmHost::new().bind("rest", |_| unreachable!()).bind("wake", |_| unreachable!())
        .run(&mut wire, &journal, &ExecId::new("twice"), &method, None).unwrap_err().to_string();
    assert!(refused.contains("method declares effects \"rest\" and \"wake\" under one tag 1"), "{refused}");
}
```

## Servitor's edges, checked

The three edges Servitor ships as tag-bound libraries, the ones
`x0k-artifact-admission`'s tests build, were run through the test on
2026-10-05, each built from its own manifest
(`cargo build --manifest-path substrate/cells/servitor/edges/<edge>/Cargo.toml`):

```text
edge_conformance target/debug/libservitor_mcp_call_edge.so mcp_call=servitor_mcp_call
edge_conformance target/debug/libservitor_turn_state_edge.so turn_state=servitor_publish_turn_state
edge_conformance target/debug/libservitor_acp_oracle_edge.so acp_oracle=servitor_acp_oracle_call
```

| edge | abi-version | exported, answers, empty-request, out-too-small, repeated, concurrent |
|---|---|---|
| `mcp_call` | `ok`: declares 1 | all `ok` |
| `turn_state` | `ok`: declares 1 | all `ok` |
| `acp_oracle` (`servitor_acp_oracle_call`) | `ok`: declares 1 | all `ok` |

All three answer every probe in the envelope (`parse request: …`,
`parse turn request: …`), refuse a short buffer with `-1`, and hold under
repeated and concurrent calls. The first run, on 2026-10-05, found none
declaring a version; Servitor added the export to each (21ff1c24,
f42214bb), and the re-run passes all seven checks for each library with
none under grace.

What the probes cannot reach, reading found, and Servitor has since closed:

- **`mcp_call` and `acp_oracle` built with `panic = "abort"`**, so a panic
  inside a call would have ended the host and every execution in it,
  against "Panics and aborts". Both now unwind and catch at every exported
  entry, the legacy turn entries included, as `turn_state` already did
  (`ffi_guard`; its manifest records the drives `panic = "abort"` killed on
  2026-08-13), and each library has a test that a panicking call answers
  an error while the host survives.
- **`acp_oracle`'s turn entries are not version-1 entries.**
  `servitor_acp_oracle_turn` and `servitor_acp_oracle_turn_with_images_v1`
  take six arguments, an event callback and its context among them, so
  they are not `CallFn` and no host of this ABI can bind them; calling them
  through the harness would be undefined. Servitor binds them with a
  carrier of its own (`rust-host/src/acp_oracle.rs`), as it binds
  `turn_state` for presence (`rust-host/src/turn_presence.rs`); neither
  carrier reads the version symbol, so the grace period's end does not
  reach them until they bind through `edges::library` or `edges::pinned`.
  The same library's `servitor_acp_oracle_call`, the entry an admitted
  binding calls, is a version-1 entry and passes above.
- **`pause` is not a library.** It is bound by tag in-process (`--pause`,
  `edges::pause`) and never crosses this ABI, any more than the clock, the
  store read or the checks edge do; the harness has no library to load
  for it. Its contract is its chapter's (`x0k:implementation/plan-vm/vm-host`,
  "Edges bound by tag").

## What is open

- **The grace period ends at 0.3.0.** `UNDECLARED_IS_CURRENT` turns false
  in that release. Servitor's three libraries already declare version 1;
  an outside edge without the export binds until then and is refused
  after.
- **Panics the probe does not reach** are not checked: the test sees an
  abort only where a malformed or empty request causes one.
- **A capability binding hands no context of its own.** `pinned::capability`
  binds through `Artifact::bind`, which opens a library with none; an
  embedder that has one calls `Artifact::open` first. The `vm_host`
  process hands `--context` to path-bound libraries only.
- **A datum answer's `recorded` is checked only when it answers.** The
  probes are all refused, so a datum entry that answers a value that is no
  table, or a `recorded` that is no object, is found by the host at the
  call and by the edge's own tests before it.
- **One context per library per process.** A host that runs executions
  needing different contexts in one process cannot give a library both;
  what differs per execution belongs in the request.
- **No file loader reads a library's scopes or places.** A library
  linked into its host states them through `RoleLibrary`, read by
  `LinkedLibrary::scopes` and `LinkedLibrary::places`
  (`x0k:implementation/platform/runtime-library`). `vm_host`'s
  path and pinned loaders do not look up `x0k_edge_scopes` or
  `x0k_edge_places`, so a library loaded from a file is held by its own
  refusal alone, the poorer form above.
- **The embedding API rebinds silently.** `VmHost::bind` replaces an
  earlier binding of the same operation; only the `vm_host` process
  refuses it. The library API is not the promised surface, but a host
  built on it inherits the old behaviour.
