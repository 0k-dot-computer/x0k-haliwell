# x0k-runtime: the machine

The machine of cogs (`x0k:architecture/machine-of-cogs`). Its sources are
tangled from `corpora/x0k/implementation/platform/runtime.md`: edit the
chapter and re-tangle, never the `.rs` files.

## Capability mismatches degrade; nothing regresses to the mean

Where adapters differ (PLAN, WebAssembly, native), the richer one defines the
model and the machine supplies what the poorer one lacks
(`machine-of-cogs` §6). Never define a contract, an identity or a behaviour
at the lowest common denominator so that every adapter can meet it.

- A closed procedure's identity is its pin. A WebAssembly closure gets one by
  being described as a PLAN value and pinned; PLAN's own identity is never
  demoted to a format both could share.
- An adapter without snapshots resumes by replaying its journal; PLAN keeps
  its snapshots.
- A PLAN law used as a handler by PLAN code stays plain application; only a
  call that crosses adapters becomes an effect between cogs.
- The same rule governs views: a computation no specific editor can show
  gets the generic one, and never loses the specific one elsewhere.

If a change makes one adapter worse so that two adapters look alike, it is
the wrong change: supply the missing capability instead, and record what the
poorer adapter lacks in §6's capability matrix.

## Tests

The default suite is validation rung 1 (`docs/agent/validation-rungs.md`):
the warm suite runs under 10 s, no test runs over 1 s, and nothing spawns a
process, sleeps on the wall clock or reads outside the lane. Crash sweeps run
on `sim`. `tools/wasm32-check` runs this crate's suite under wasm32.
