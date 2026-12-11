# Haliwell embedded host: public surface

```turtle folio:document
architecture:haliwell-public-surface a x0k:Architecture ;
    x0k:status "proposed" ;
    x0k:summary "The published embeddable Haliwell stack (x0k-cell-hosting, x0k-cell-cog, x0k-cell-manifest, x0k-runtime-wasm, x0k-wasm-guest, x0k-budgeted-dir, and the standalone x0k-haliwell-host sidecar binary) promises both an in-process library host and an out-of-process sandboxable sidecar binary over bidirectional x0k-operation-session for embedding applications: capability-gated HostSupplied edges, declared ServiceGrant and EffectCeiling enforcement, pluggable AuthorityPolicy checks, dual NativeAdapter and fuel/epoch-metered WasmAdapter cog execution (Cranelift JIT default + Pulley zero-JIT option) with configurable WasmLimits, pure-RAM ephemeral or checkpoint-compacted durable journals, optional local Ed25519 install identity with never-journaled secret digestion, and hot-swappable extension lifecycle. x0kd-specific supervision, transport, REPL, and fleet edges stay out of the published closure." ;
    x0k:concerns "haliwell", "embedding", "wasm", "capabilities", "cells", "publication" ;
    x0k:motivatedBy architecture:publication-is-the-shipping-unit,
        design:publish-a-region-as-a-repository,
        intent:49bf0a79-da0f-8c62-db84-3dd60402933f ;
    x0k:mentions architecture:plan-vm-public-surface,
        architecture:identity-public-surface,
        architecture:platform-supervision,
        architecture:security-posture .
```

## Brief

Haliwell's embeddable execution host is published on its own as `x0k-haliwell` under the MIT license across the core hosting and runtime crates (`x0k-cell-hosting`, `x0k-cell-cog`, `x0k-cell-manifest`, `x0k-runtime-wasm`, `x0k-wasm-guest`, `x0k-budgeted-dir`, and the standalone `x0k-haliwell-host` sidecar binary, alongside the published `x0k-datum`, `x0k-operation-session`, and runtime foundation). Embedding applications can either link Haliwell in-process as an ordinary Rust library or spawn `x0k-haliwell-host` inside an OS sandbox over a single bidirectional `x0k-operation-session` connection (`--fd`, `--socket`, or `--stdio`) to keep `wasmtime` out of the parent process — with zero dependency on `x0kd`, `x0k-operations`, or user-managed x0k DIDs.

x0k itself is one host behind this surface: `x0k-operations` and the supervised `x0k-haliwell` companion binary layer `x0kd`-backed storage, conveyed socket supervision, REPL hosting, and fleet edges on top of the same embeddable hosting core.

## Context

Foreign host applications need a uniform, capability-enforced runtime for backend extensions:

- first-party built-in extensions that run at native speed (`NativeAdapter`) without bypassing manifest grants or host authority checks,
- dynamic or untrusted third-party extensions that run inside an import-free `wasmtime` sandbox (`WasmAdapter`) with deterministic fuel or wall-clock epoch bounds and strict linear-memory ceilings,
- a single function-level capability gateway (`HostSupplied` + `HandlerTable`) enforcing exact `/service/operation` allowlists, `EffectCeiling` tiers, and host-supplied `AuthorityPolicy` rules,
- invisible, zero-ceremony local key custody (`EmbeddedIdentity`) for never-journaled inputs and optional local fact storage without exposing x0k identities to end users.

Previously, `x0k-cell-hosting` and `x0k-runtime-wasm` existed as MIT crates, while `struct Haliwell`, `VerbAsk` dispatch, and `ServiceGrant` admission remained inside `LicenseRef-Proprietary` `x0k-operations`, and `x0k-runtime-wasm` was not yet wired into `CellHost` or paired with a Rust guest SDK.

## Decision

### 1. Embedded host builder and lifecycle (`x0k-cell-hosting::embedded`)

**Decides:** how a foreign host constructs, configures, invokes, hot-swaps, and shuts down an isolated Haliwell host in-process.
**Invariants:** `EmbeddedHaliwell` holds no process-global singleton state; multiple independent instances coexist in one process without sharing handlers, keys, or journals. A host configures `data_dir` or in-memory execution, `EmbeddedIdentity` (`None`, `InstallKey`, or `Delegated`), `HostSupplied` service handlers, and an optional `AuthorityPolicy`. Extensions are registered natively (`register_native`) or loaded as WebAssembly (`load_wasm`, `hot_swap_wasm`, `unload`) and invoked through one typed `ask` verb contract.
**On failure:** every refusal returns a typed `HostRefusal` (`Unbound`, `CeilingExceeded`, `AuthorityDenied`, `FuelExhausted`, `EpochExpired`, `MemoryLimitExceeded`, `HashMismatch`, `NeverJournaledUnkeyed`, `NotSeated`, `InvalidManifest`).
**Checked by:** `x0k-cell-hosting` embedded conformance suite (`substrate/crates/platform/x0k-cell-hosting/tests/embedded/embedded_host.rs`).

### 2. Default-deny function-level gateway (`HostSupplied`, `ServiceGrant`, `AuthorityPolicy`)

**Decides:** how an extension reaches host capabilities.
**Invariants:** an extension reaches only operations explicitly listed in its manifest's `DeclaredService` (`ServiceGrant::tools`, exact `/service/operation` match, no prefixes or globs) and within its `EffectCeiling` (`ReadOnly` < `LocalWrite` < `External`). Before any host handler executes, the host also evaluates its `AuthorityPolicy` over the extension identity, operation, declaration, and caller principal.
**On failure:** undeclared operations, ceiling escalations, and denied authority checks fail closed before the handler runs.
**Checked by:** gateway and authority tests in `x0k-cell-hosting`.

### 3. Dual-runtime execution and `DatumArena` WASM sandbox (`x0k-cell-cog`, `x0k-runtime-wasm`, `x0k-wasm-guest`)

**Decides:** how native and WebAssembly extensions execute under one host contract.
**Invariants:** `CellHost` supports `PlanAdapter`, `NativeAdapter`, and `WasmAdapter` (`x0k-runtime-wasm`) behind one `Adapter` contract. Every `.wasm` module is admitted import-free (zero WASI or ambient OS imports), verified against its manifest `sha256` when pinned, bounded to `MAX_MODULE_BYTES` (8 MiB), `MAX_MEMORY_BYTES` (64 MiB), and `MAX_IO_BYTES` (8 MiB), and metered by `Metering::Fuel` (deterministic instruction accounting, default) or `Metering::Epoch` (wall-clock deadline). `x0k-wasm-guest` provides the canonical Rust `wasm32-unknown-unknown` guest helper over the `cog_alloc` / `cog_step` `DatumArena` linear-memory ABI.
**On failure:** modules with host imports, bad hashes, memory overruns, infinite loops, or malformed `DatumArena` outputs trap or fail admission without crashing the host process.
**Checked by:** `x0k-cell-cog`, `x0k-runtime-wasm`, `x0k-wasm-guest`, and `x0k-cell-hosting` sandbox escape tests.

### 4. Invisible local identity and `NeverJournaled` hygiene (`EmbeddedIdentity`)

**Decides:** how an embedded host handles cryptographic identity and secret inputs without user-managed DIDs.
**Invariants:** `EmbeddedIdentity::InstallKey` loads or mints a 32-byte Ed25519 key in a `0700` directory with `0600` atomic writes, derives a zeroized never-journaled digest key, and attributes acts to the install principal (or a per-call host-supplied principal under `EmbeddedIdentity::Delegated`). Inputs declared `NeverJournaled` are digested in memory under that key and never written plaintext to cog journals or logs; when `EmbeddedIdentity::None` is configured, never-journaled calls are refused by name.
**On failure:** corrupted key files or unkeyed never-journaled calls fail closed.
**Checked by:** `NeverJournaled` and `EmbeddedIdentity` tests in `x0k-cell-hosting`.

### 5. Standalone MIT sidecar binary (`x0k-haliwell-host`)

**Decides:** how an embedding application runs dynamic WebAssembly extensions out-of-process without linking `wasmtime` into its main daemon or UI process.
**Invariants:** `x0k-haliwell-host` speaks one bidirectional `x0k-operation-session` / `x0k-operation-wire` / `x0k-datum` stream over `--fd <N>` (inherited Unix `socketpair`), `--socket <PATH>`, or `--stdio` (all logs strictly to `stderr`). It defaults to `--engine cranelift` (paired on macOS Hardened Runtime with `allow-jit` + `allow-unsigned-executable-memory` scoped strictly to the sidecar) with `--engine pulley` as a zero-JIT, zero-entitlement option alongside shipped deny-by-default Seatbelt profiles, runs in `--ephemeral` pure-RAM mode (zero disk writes, O(1) memory via pre-checkpoint pruning) or `--data-dir` durable mode (checkpoint-anchored atomic journal compaction + budgeted artifact directory), accepts configurable `WasmLimits`, and delegates every permitted host capability back to the parent over reverse `cap.invoke` carrying the parent-minted `ask_id`. The parent validates `ask_id` provenance and holds all credentials and application storage; `x0k-haliwell-host` holds zero credentials. x0k's internal spine host binary (`x0k-haliwell`) remains outside this publication.
**On failure:** undeclared capabilities trap locally before touching the wire; forged or stale `ask_id` values are refused on the parent router; WASM fuel, epoch, OOM, WASI-import, and hash failures trap without crashing the sidecar; closing the parent stream (EOF) causes the sidecar to exit cleanly with zero orphan process.
**Checked by:** `substrate/crates/platform/x0k-haliwell-host/tests/host_process.rs`.

### 6. Clean MIT publication closure

**Decides:** what the standalone `x0k-haliwell` publication excludes.
**Invariants:** `x0k-cell-hosting`, `x0k-cell-cog`, `x0k-cell-manifest`, `x0k-runtime-wasm`, `x0k-wasm-guest`, and `x0k-budgeted-dir` have zero `LicenseRef-Proprietary` internal dependencies and zero dependency on `x0k-operations`, `x0k-transport`, `x0k-stages-edge`, or `x0kd`.
**On failure:** `tools/verify-publication` and license closure checks fail before release.
**Checked by:** `corpora/x0k/publications/x0k-haliwell/x0k-haliwell.md` and `tools/verify-publication`.

## Rationale

**One hosting home (`x0k-cell-hosting`).** Keeping embedded hosting inside `x0k-cell-hosting` avoids a second parallel host abstraction beside `x0k-operations`: `x0kd` and foreign hosts share one capability gateway and one `CellHost` runtime.

**`DatumArena` core-WASM ABI first.** `x0k-runtime-wasm` already enforces import-free execution, deterministic fuel replay, epoch deadlines, and zero-copy `DatumArena` slabs on `wasmtime 48` LTS (security-supported through August 2028). Pairing it with `x0k-wasm-guest` lets Rust extension authors compile directly to `wasm32-unknown-unknown` today; an optional WIT Component Model adapter can be added alongside it later without changing `HostSupplied` or `ServiceGrant`.

## Consequences

- Foreign applications can link `x0k-cell-hosting` under MIT and run native and WASM extensions in-process with zero `x0kd` dependency.
- `x0k-budgeted-dir` becomes MIT so `x0k-runtime-wasm`'s incremental Cranelift cache carries no proprietary dependency.
- `x0k-operations` remains the `x0kd`-specific wrapper (conveyed supervision, REPL, fleet edges) delegating generic host primitives to `x0k-cell-hosting`.
