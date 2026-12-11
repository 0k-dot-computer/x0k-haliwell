# Haliwell: the execution host, the shared runtime apart from x0kd

```turtle folio:document
implementation:platform\/haliwell a x0k:Implementation ;
    x0k:status "draft" ;
    x0k:summary "Haliwell, the execution host, runs the shared runtime (the machine of cogs, the cell host and REPL sessions) in a process of its own, under the supervisor, apart from x0kd. It is one library with two embeddings: the supervised process, and a short-lived command that runs a cell in-process with no daemon. It reaches x0kd only through handles the supervisor conveys, as a caller of x0kd's operations on one session and a callee of forwarded cell calls on another. x0kd stays the store's single writer: the host opens the spine read-only or not at all, commits only through x0kd's conditional append under its cog incarnation's fence and the call's invocation id, and never holds a key. With x0kd down, reads go on with their age, a converging cell's writes become proposals the host keeps and the cell reads back, a leased cell's writes wait for x0kd up to the caller's deadline and are then refused as not performed, and anything that needs x0k's authority refuses by name." ;
    x0k:concerns "shared-runtime", "execution-host", "process-boundary", "degrade", "supervision" ;
    x0k:motivatedBy intent:e673378b-9860-9741-51d8-493c201e4933 ;
    x0k:implements architecture:process-topology,
        architecture:machine-of-cogs ;
    x0k:mentions architecture:operation-surface,
        architecture:write-modes,
        architecture:fold-checkpoints,
        architecture:query-subscriptions,
        architecture:applications-are-tenants,
        architecture:fallback-agent-plane,
        architecture:platform-supervision .
```

This chapter is a design draft for review. It names the process, its
reach into x0kd, how it degrades, and the slices that build it. It
tangles nothing yet; each slice that lands moves its part from here into
code and into the chapter that owns that code.

It answers intent `977376bb`'s first step ("the runtime host apart from
x0kd") and is the design of X3 (`e673378b`), the execution host process
under `236a5fe0`. It holds to the ten review constraints runtime core set
for this host (`runtime-host-review-constraints`, 2026-10-23); where it
reads one of them, the constraint is cited as c1 to c10.

## What holds

These are the invariants the slices prove. Each slice below names the
test that decides its part, red first.

1. **One storage abstraction, one serializer.** Every process, the host
   and x0kd alike, reads and writes the store through the same storage
   interface. It answers reads concurrently and serializes writes only as
   far as the data needs: a leased area's writes run serially under its
   cog incarnation, converging writes only take the owner's append order. No process
   appends beside the owner (c1). The interface names no backend, so the
   entry store can later leave SQLite without any caller changing
   (operator, 2026-10-25).
2. **A write commits at most once, and never late.** A write the host asks
   for carries the call's invocation id and the read cursor it was decided
   on. x0kd's conditional append refuses a stale cursor and answers a
   repeated id with the first outcome. A write refused as not performed
   never applies afterwards (c2, c8; `operation-surface` §12a).
3. **One cog incarnation per cell.** A cell's cog has one writer. Its cog incarnation is a
   generation the owner holds, so a superseded cog incarnation commits nothing,
   whichever process held it (c5; `write-modes` §3).
4. **Who asked comes from the handle.** The asker is stamped from the
   connection a call arrived on, never read from the body (c4).
5. **No key enters the host.** Signing happens in x0kd, at commit (c6;
   `entry-based-substrate` §9).
6. **Reach is conveyed.** The host resolves no address and reads no
   endpoint file. Every handle it holds was handed to it (c7;
   `process-topology` §8).
7. **One dispatch implementation.** The code that incarnates a cell and asks
   its cog is the code x0kd runs today, moved, not copied (c3).
8. **Cost.** A forwarded cell call adds one held local hop: about 5 µs
   per round trip on the operation wire, plus the forwarder's own work.
   V2's benchmark measured one small call there and back over a socket
   pair through a session at a median of 4.99 µs (4.28 to 6.29, five runs,
   arca at load 29 to 76), against 6.32 µs for the same frames written and
   read by hand, so the session adds no measurable cost. The standalone
   command answers a cell with no store read set within 200 ms of process
   start, the budget of a Claude Code hook.

## The process

The execution host is one library, `Haliwell`
(`x0k-operations` `operations::haliwell`, from S1). What a host holds for
its cogs is one value of it, composed of three parts: `SessionsHost` (the
shared shell, the REPL sessions' host, its scripts and the cells offered to
sessions), `CellCogs` (the cell host and its cog incarnation) and `Fences` (the
carried cells' cog incarnation fences). Two in one process share none of it. A core
is handed the Haliwell its cells are hosted on (`x0k::host_on`); one handed
none uses the process's, the one adapter left, which the cog edge needs
because it reaches no core. The handles a Haliwell is conveyed
(`Conveyed`) arrive with S4. The read side's held views are not the
host's: they and the read-verb fold pool are one value the read side owns
(S1b). It owns:

- the `SharedShell` over `<profile>/cell-journals/cogs/journal.x0kj`, the
  cog journal (its single writer by flock, as now);
- the `CellHost` that incarnates cells on that shell, carried cells included;
- REPL sessions, which are cogs on the same shell (`repl-host`);
- the cog checkpoints beside the journal, which are its own cache.

It has two embeddings.

- **The supervised process**, `x0k-haliwell`, started by
  `x0k-supervisor` from a spec in `x0k-daemon-tools` beside x0kd's, with
  restart always and a start order after x0kd's. It does not wait for
  x0kd: x0kd absent is a live absence, and the host serves what it can
  without it (see "Down").
- **The standalone command**, `x0k-run`, constructs an `Haliwell`
  inside the command, from the release the node last followed, with
  whatever reach it holds: none of x0k's when x0kd is down, carriers such
  as the debug-net edge always. It runs a program or any short-lived
  composition of cogs under a grant file (`platform/run.md`: the program
  holds what its grant names and no more). A cell is one case of it:
  `x0k-cell <cell> <verb> '<json>'` incarnates the cell and asks the verb on
  the same host, and stays a command of its own only because cell faces
  are generated per cell. This is the fallback `fallback-agent-plane` §8
  asks for and `b740374b` builds. It replaces two hosts: `x0k-run`'s
  `x0k_repl_host::Host`, and today's `x0k-cell`, which starts a whole
  embedded core with a throwaway identity over a private store (operator,
  2026-10-25: one library behind both).

A run holds two kinds of authority and keeps them apart. Local authority
is what its grant file names (fs mounts and commands, as the user's uid)
and carriers' own keys; it stays whether or not x0kd runs. x0k's authority
(x0k grants, signing, store admission, pairing) is never taken by a run or
by the supervised host while x0kd is down; an operation that needs it
refuses by name (operator, 2026-10-25, Q3).

The process also holds `connector_edge::COPIES`, the manifest copies this
process pinned, each keyed by its canonical path with the roster manifest it
was copied from, so the connector binding binds a pinned copy as its roster
cell (`6edc0e90`). It becomes a field of the one value with the rest.

What moves out of x0kd: `cog_edge::shared()`, the statics above, lazy
cog incarnation, and the write half of `cell_dispatch_verb` (`answered_by_cog`,
`asked_of_cog`). What stays in x0kd: the storage owner, identity and key
custody, authorization, sync, the view service that answers read verbs
beside the data (CM1.7, M1.6), and the face endpoints. When the cutover
is done, x0kd builds and passes its suite with every cell crate removed
(KERNEL, "residency").

**One journal of cogs per node.** Where the node runs an execution host
(`x0k_daemon_tools::specs::node_runs_execution_host`: on Linux, where the
host's binary resolves as the catalog resolves it; macOS and Windows once the
host's port to each lands) and the supervisor wires it to x0kd
(`x0k_daemon::server::runs_beside_a_host`), the host keeps the node's journal
of cogs, `cell-journals/host`, and x0kd keeps none: it holds no Haliwell, incarnates no cog,
and forwards every cell with a cog (`served_by_host`: the carried `intent` and
`sessions`, and the cells with programs of their own, the REPL's among them)
over `cell/ask`. Its old `cell-journals/cogs` takes no cog. Until the
supervisor conveys the host, a forward is not sent and is answered
`host_restarting`. Where no host runs (macOS and Windows until the port
lands, or a Linux node the host's binary has not shipped to), and for an
x0kd started with no host wired to it (by hand, or as a scratch probe on its
own profile), x0kd keeps that journal and incarnates those cells itself, as any
core handed a Haliwell does. Either way each journal has one writer, and no
lock is shared.

## Reach: what the host needs from x0kd, by kind

`degrade-by-kind` sorts every piece into a carrier, state or authority.
The host's needs sort the same way.

| Need | Kind | x0kd up | x0kd down |
|---|---|---|---|
| Commit a cell's facts | state | x0kd's conditional append, over the caller session | converging: a proposal the host keeps; leased: held to the deadline, then refused as not performed |
| Hold a cell's cog incarnation | state | a cog incarnation generation the owner keeps | the host keeps its last generation; nothing commits until x0kd answers |
| Read a cell's read set | state | x0kd's view service, beside the data and warm (CM1.7) | the host's own read-only snapshot, its cut and age shown (S7), read through the storage edge once it serves reads (`37be7994`) |
| Fold checkpoints (spine folds) | state | the owner's checkpoint operations (`fold-checkpoints` §2) | none put; a fold resumes by refolding |
| Cog checkpoints | the host's own | the host's own files | the same |
| Sign a commit | authority | in x0kd, at commit | none: no commit happens |
| Authorize a caller | authority | x0kd at the face; the host per cog grant | refused by name ("x0k is unreachable") |
| Mint or revoke a grant | authority | x0kd | refused by name |
| Time, entropy | the host's own | the host's clock (one `now` stamp, c3) | the same |
| Carriers (debug-net, harness sessions) | carrier | their own keys | the same; they run in ordinary operation too |
| Sync | none | out of scope (c10) | out of scope |

A cell's write mode, already in its manifest, decides what its writes do
while x0kd is down. A converging cell's commits are refused for nothing
another node wrote (`write-modes` §2), so a proposal applied later merges:
the sessions cell's delivery frontier, seen-ids window and receipts are
unions and appends by id. A leased cell's commit is conditioned on what it
read under the lease (`write-modes` §3), so a write decided while x0kd is
away is held for the caller's deadline and then refused, never applied
late. No new manifest field is needed.

A proposal is not a commit. The host keeps it in a proposal journal of its
own (one writer, the host; it survives the host's restart), shows it to the
proposing cell's reads as pending and labelled so, and sends it to x0kd
when x0kd answers. A proposal keeps the act's id, its fingerprint and its
valid time, recorded when the proposal was made (`Act.valid_time`), so a
late commit says when it was decided, not when x0kd came back, and a
resend answers `Replayed` or commits, never twice. x0kd's conditional
append decides it, and signs it at commit (invariant 5). This is
the read-your-writes the sessions cell needs (a second delivery pass in an
outage sees the first pass's frontier), and it is not a second store: the
spine never sees a proposal until its owner commits it.

## How the host reaches the storage owner

Today's commit path cannot cross a process: `SpineFacts::commit` needs the
in-process owner handle (`SpineAppender::existing_owned`) and fails
`NoOwner` without it. Every process, x0kd included, should instead reach
the store through one storage interface (operator, 2026-10-25), the one
Sync's storage-edge work (`0de516c3`) and data homes (`88479029`) are
shaping. The host is one more caller of it, not the owner of a private
variant. What the host needs from that interface, called `OwnerOps` in
this draft until Sync's interface takes its place:

- `commit(incarnation, act, facts)`: the conditional append that exists today,
  `append_fact_group_operation_covered` (`facts_edge.rs:902`): one
  transaction naming the act's id and fingerprint, its read set (watermark
  and entities) and its cover (classes and prefixes). It answers
  `Committed(stamp)`, `Replayed(stamp)` for a repeated id with the same
  fingerprint, `Conflict` for a repeated id with another fingerprint, and
  `StaleRead` when anything the act read moved past its watermark. The
  host's commit adds only the cog incarnation, checked in the same transaction, and
  one more answer, `Superseded { current }`. The owner issues each
  cog incarnation's generation (`incarnate`) and every carried commit names it
  (`facts-edge`, "Offered to a carried cell"); in one process the host's
  `CogIncarnationFence` keeps only the announcements and the commits in flight,
  and holds no lock across a commit. (`submit_cursor`, a MAX-merge, is a
  delivery cursor such as the sessions cell's frontier, not the commit's
  read.)
- `probe(act)`: the outcome of an act by its id, looked up and never
  committed. A resend under the same id and fingerprint is not a probe: it
  commits if the first never landed, which for a leased write already
  refused as not performed would apply it late and break invariant 2. The
  owner already serves one on its read path: `Operation::Receipt { log, id }`
  (`x0k-storage-edge`), answering `Receipt(Some)` with the operation's
  fingerprint, fact stamp, watermark and results when it committed, and
  `None` when nothing committed under that id. It reads the operation log by
  authority and id, with no facts. Once the cog incarnation fence lands
  (`a0310525`), a commit refused as superseded is recorded under its id in
  the same transaction as the refusal, so `Receipt` answers
  `Superseded { current }` rather than unknown, and the host can tell
  "never arrived" from "refused";
- `incarnate(cell, host)`: the next cog incarnation generation for a cell, a monotone
  counter in the owner's store advanced by an idempotent operation; the
  owner refuses, by name and inside the append's transaction, a commit
  whose cog incarnation is below the cell's current one (Sync builds it, after
  B2b);
- `read(read set, cut)`: the reads a cell's read set takes. While x0kd is
  up they go through x0kd's view service, beside the data and warm, so one
  process holds each set's view. The host opens a read-only snapshot of its
  own only while x0kd is down (S7), labelled with its cut and age. It opens
  the store's file directly only until the storage edge serves reads
  (`37be7994`); then x0kd and the host both read through the edge, and the
  host opens no store file of its own. Opening
  one costs nothing; its caches do: held views are per process, and a
  second holder pays its own cold first read (de162935: up to 195 s on
  arca under contention) and holds the set twice;
- `checkpoint_put`, `checkpoint_get`, `checkpoint_discard`,
  `checkpoint_list`: the owner's checkpoint operations (B2b); `get`
  answers whether the checkpoint can still resume, and `put` verifies its
  watermark's entry.

The conformance suite runs against every backing.

Writes are serialized as the data needs and no further. Over-serializing
is a cost to avoid: a converging write takes no lease, and two cells'
writes never wait on one another beyond the owner's append.

The first backing is x0kd's operations, reached in-process through X1 and
then over the socket through X2.3's client Dispatcher. If Sync's storage-edge
assessment (`0de516c3`) decides that the host reaches the owner directly
through a conveyed storage handle, a second backing implements the same
interface over that handle, passes the same conformance suite, and is
bound in its place (`principle:interface-first`). The host needs the same
operations either way, so the storage-edge decision does not block it. Q1
decides only how `read` is backed while x0kd is down: by a read-only
snapshot the host opens on the store's file itself (S7). That open is
temporary by design: `37be7994`, under `0de516c3`, moves the snapshot read
onto the storage edge and deletes the direct open, so x0kd and the host
both read through the edge.

## How it calls and is called

On the operation wire: canonical CBOR frames (V1a), sessions with many
calls in flight and out-of-order answers (V2), one direction per
connection. The host holds two connections per x0kd incarnation:

- **Caller session**, host to x0kd: `OwnerOps`, and any other x0kd
  operation a cog's grant covers, through X2.3's Dispatcher.
- **Callee session**, x0kd to host: x0kd forwards each face's write verb
  for a hosted cell; the host serves it with V2's `serve` and a `Callee`
  that is the moved dispatch.

Faces keep calling x0kd, as now. x0kd authenticates the face, stamps the
asker, checks the face's authority over the cell, and forwards. The host
checks each cog's grant (`236a5fe0`: the runtime is the one enforcement
point for cogs). Each side re-checks what it owns; co-location grants
nothing (c7).

Two fields go into the frame in the V2 slice, agreed with runtime core,
because the frame is closed and adding a field later is a session version
change:

- `trace`: optional text, a W3C traceparent carried as given, so the
  host's events join the caller's trace (c9);
- `on_behalf_of`: optional text, the asker's identity as the forwarder
  stamped it; on a host call into x0kd, the cog the call is for
  (`236a5fe0`: "the cog's identity on each request, for provenance, not
  authorization"). A session refuses a frame carrying it unless the
  connection's policy marks it a forwarder's (`SessionPolicy.forwarded`,
  set by whoever accepts or conveys the connection, never read from the
  wire), naming "on_behalf_of on a connection that is not a forwarder's",
  and the callee never hears it. A body can never name its own asker (c4).
  One session per asker was weighed and refused: it multiplies connections
  by askers and breaks x0kd's one held hop. The rule is the wire's caller
  rule (`operation-surface` §1) and `service-authorization` §2, where a
  forwarder is a role on the local-trust shape, not a fifth caller shape;
  the operator approved it.

The caller sends an `Ask` (id, deadline, operation, class, argument,
trace, on_behalf_of); the callee receives a `Heard` (operation, class,
argument, trace, on_behalf_of).

A conveyed socket pair's trust comes from its conveyance, not from peer
credentials: the supervisor that conveys both ends is the authority, and
`forwarded` is how the endpoint states it. V4's one listener is for dialed
clients and is unaffected.

## Conveyed reach and x0kd's restarts

The supervisor starts both x0kd and the host, so it conveys the
connections between them (`x0k:implementation/sync/conveyed-sessions`).
At spawn each of the two inherits one control descriptor from the
supervisor. Whenever either starts, the supervisor makes two fresh socket
pairs and sends each process its two ends over its control descriptor
(`SCM_RIGHTS`): the end it opens its caller session over and the end it
serves the other's on. A process not yet started has its ends held for it
until it is. So an x0kd restart reaches the host, and a host restart
reaches x0kd, as fresh handles, not as a reconnect loop, and neither ever
dials (c7) (coordinator, 2026-10-28). The supervisor stays
mechanism only (`platform-supervision` §1): it moves descriptors and
decides nothing.
Haliwell's own endpoint for any caller (Q7, S11) is the one address it
publishes: a local unix socket, callers known by peer credentials, serving
only operations that opt in, and taking from them proposals, never
commits or authority.

x0kd is reachable by the host because it is wired to it explicitly, not
because any process may find it (operator, 2026-10-25, Q2). Faces that
call operations meant for any caller (the CLI's) keep reaching x0kd as
they do today; that is a property of those operations, not of the host.

An x0kd incarnation is a boundary for the host:

- on loss: calls in flight on the caller session settle as unknown and are
  probed under their ids later, a leased write answering once its probe
  settles it (`x0k:implementation/platform/haliwell-reach`); new leased
  writes wait; converging writes queue as proposals; reads go on from the
  snapshot;
- on new handles: wait for x0kd's `auth.auto_unlock.settled` (measured 2
  to 6 s after a restart), not a timer; probe every unknown; send queued
  proposals in order of their ids; keep the cog incarnation generation, which the
  owner holds in the store; drop read views whose store incarnation
  changed (`ViewsRefused::Replaced`).

## The session record

The host writes the record of every session it hosts, `x0k:session/<id>`,
through one sink, `SessionRecords`: a hosted thing reports its session's
opening and its end, and the host commits the record. Its shape is the
agent edge's sink as landed (`0a26e486`): `opened { session, runtime,
account, workdir }` and `ended { session, reason }`, with the host
stamping who and when; S9 reuses it unchanged. The agent edge
already reports through this shape (`9e20bdcb`, `f8f6f810`); REPL sessions
and servitor drives report through it too, so drives become session
records (`0840307e`) with no second path. While x0kd is down a session
record is a proposal like any other converging write.

## What this deletes

- x0kd's runtime construction and every process-global listed under "The
  process", replaced by fields of one value.
- The write half of `cell_dispatch_verb` in x0kd, which becomes a
  forwarder.
- Today's `x0k-cell` embedded backend (a private store, an owner and a
  throwaway identity, started per call), replaced by `Haliwell` with
  the reach the command holds.
- The process-local cog incarnation generation, replaced by the one the owner
  keeps; the host's fence keeps only the announcements and the commits in
  flight.

## Slices

Each slice is a child intent of X3 (`e673378b`). Each names its red-first
test and what it waits on.

1. **S1, one host value** (landed, `70502b5f`). `Haliwell` holds the
   shared shell, REPL sessions, the cell host, cog incarnation and the carried
   cells' fences as fields; x0kd hosts its cells on one in-process, so it is
   the one implementation from the start. Proved by two hosts in one
   process keeping their shells under their own directories (red first on
   the old code) and by two cores, each on a Haliwell of its own, incarnating
   and journaling a carried cell apart.
   **S1b, the read side's value** (`1519f317`). The held views (`cell_views`:
   `HELD`, `GATES`, `BEHIND`, `READ_VIEWS`, `HELD_WHOLE`) and runtime core's
   read-verb fold pool become one value the read side owns, so x0kd's view
   service holds each set's view once. Waits on nothing.
2. **S2, commit through `OwnerOps`.** The carried facts edge commits
   through `OwnerOps`, backed by x0kd's operations through X1
   in-process. Red first: a host given no in-process owner handle commits
   a carried cell's write (today `NoOwner`, `facts_edge.rs:907`); an act
   whose read moved past its watermark answers `StaleRead`; and the probe,
   `Operation::Receipt`, answers a committed act's receipt and `None` for an
   id never committed, without committing anything (its `Superseded` case
   comes with `a0310525`). Waits on nothing for the in-process backing; the socket backing
   waits on X2.3. Before V2: yes.
3. **S3, the cog incarnation is the owner's.** Cog incarnation generations are kept by the
   owner and named by every commit. Red first: restarting the owner under
   an incarnated cell, the next write commits (measured today: "cog incarnation 1 is
   superseded by cog incarnation 2, so it commits nothing"); two hosts incarnating one
   cell, only one commits. Waits on Sync for the owner operation. Before
   V2: yes, in-process.
4. **S4, the supervised process with conveyed reach.** A spec in
   `x0k-daemon-tools`; on every start of x0kd or the host the supervisor
   makes fresh socket pairs and sends each its ends over its control
   descriptor (`conveyed-sessions`). Red first, rung 2: the host reaches
   x0kd only through conveyed descriptors, after x0kd restarts it holds new
   ones without dialing, and after the host restarts x0kd does. Its first
   gate for the runtime host step (`2a089145`): a carried cell incarnated in
   the separate process commits through x0kd and survives a host restart.
   Units: S4.1 the conveyance (rung 1), S4.2 the supervisor, S4.3 x0kd's
   ends, S4.4 the `x0k-haliwell` process, each landed dark until the
   operator's switch.
5. **S5, x0kd forwards.** x0kd forwards a hosted cell's write verbs over
   the callee session; the frame carries trace and on_behalf_of. Red
   first: the host hears the asker x0kd stamped from the face's connection,
   not whatever the body claims; a frame carrying on_behalf_of on a
   connection not marked a forwarder's is refused by name before the callee
   hears it; the intent cell's journal and timeline are the same as when
   x0kd runs it. Waits on V2, X2.3, CM1.7.
6. **S6, down.** With x0kd down, a converging cell's write becomes a
   proposal the cell reads back, and a leased cell's write is held to the
   deadline and refused. Red first, rung 2, x0kd killed mid-session: the
   session survives, reads answer, a held write lands exactly once after
   restart, and a refused write never lands. Waits on S2 to S5 and on
   `degrade-by-kind` landing.
7. **S7, reads while down.** The host answers a cell's read verbs from a
   read-only snapshot with its cut and age while x0kd is down. Red first:
   with x0kd stopped, `intent ready` answers, labelled with its age. Waits
   on S1b, whose read-side value it builds its own instance of. Its
   snapshot opens the store's file directly until `37be7994` moves it onto
   the storage edge. The snapshot is answered only to a caller whose uid is
   the store owner's, never as committed state, and never as a verb's
   answer on S11's endpoint: a `read_only` verb dialed there while x0kd is
   down is refused before it is asked. Its entry is the host's second private
   socket (`haliwell-process.md`, "The entry only the owner reads through"),
   which the cell face falls back to when nothing listens at x0kd's socket
   (`cell-call-face.md`). A write dialed there reads what its
   cog incarnation reads, the snapshot included. Its caller's uid is the owner's,
   and its answer is a proposal (`value_if_made`), never committed state
   (coordinator, 2026-11-01).
8. **S8, the standalone command.** `x0k-run` and `x0k-cell` build one
   `Haliwell` with only the reach they hold; x0k's edge answers a typed
   unreachable. Red first, a benchmark: first answer within 200 ms of
   process start, for the sessions cell through `x0k-cell` and a two-cog
   composition through `x0k-run`, with x0kd stopped (today `x0k-run`
   starts its own REPL host and `x0k-cell` a whole core). Waits on S1.
   Consumer: `b740374b`. Before V2: yes.
9. **S9, the session-record sink.** One `SessionRecords` seam for the
   agent edge, REPL sessions and drives; the host commits
   `x0k:session/<id>`. Red first: a REPL session and a drive each appear
   in the sessions directory with their open and end. Waits on `f8f6f810`
   and S2.
10. **S10, cutover.** x0kd stops hosting the runtime; X3's acceptance
    holds: a REPL session and the intent cell's cog survive an x0kd
    restart in the middle of a write, the write settles through its probe,
    subscriptions resume from their cursors. Then x0kd's suite passes with
    every cell crate removed. Waits on all the above and V3 (wakes).
11. **S11, the endpoint for any caller** (`b0152ea0`). One local unix
    socket, peer-credential checked, serving only operations that opt in to
    any caller; what such a caller sends is a proposal x0kd decides. Red
    first, rung 2: a short-lived process's `sessions.delivered` is kept as
    a proposal the cell reads back while x0kd is down and committed once on
    its return; an operation that does not opt in is refused by name; a
    body naming another caller is ignored. Waits on X2.2 (V4's
    `local::Endpoint` listener with peer credentials) and S6.

Spine-fold checkpoints through the owner (B2a, B2b) are Sync's; the host
consumes them through `OwnerOps` once they land and builds none of its
own.

## Decided

The operator's answers, 2026-10-25:

- **Storage (Q1).** Every process, from the execution host to x0kd, uses
  the same storage abstraction: concurrent reads, writes serialized as the
  data being written needs, and no more. Over-serializing is a cost to
  avoid, and the entry store may later leave SQLite. The host writes the
  store through that abstraction and never beside its owner. X3's line
  "the runtime never opens the store itself" is read as "never appends
  beside the owner".
- **Reach (Q2).** x0kd is wired to the host explicitly, not reachable by
  any process that finds it; some operations stay reachable by any caller
  through the CLI.
- **Authority while x0kd is down (Q3).** Neither the host nor a run takes
  x0kd's authority while x0kd is down. No listener on the host stamps an
  owner or claims x0k's authority; the endpoint of Q7 records proposals
  only.
- **Writes while x0kd is down (Q4).** By the cell's write mode: converging
  writes become proposals read back locally; leased writes are held for the
  caller's deadline, then refused as not performed.
- **One library (embeddings).** `Haliwell` behind the supervised
  process and `x0k-run`; `x0k-cell` is a thin case of `x0k-run`.
- **A short-lived run's state writes while x0kd is down (Q5).** A run
  refuses them by name; its fs and process edges still work. A composition
  that must write through an outage runs in the supervised host, which
  outlives the write and keeps its proposals. No second writer on the
  host's proposal journal.

- **A short-lived run calling the supervised Haliwell (Q7).** "re: Q7
  let's go with your rec" (through the coordinator). The agent plane's
  prompt hook is started by Claude Code, not by the supervisor, so nothing
  can be conveyed to it. Haliwell opens one local unix socket any process
  of the node's user may dial, the caller identified by peer credentials
  (SO_PEERCRED), never by its body. Only an operation whose declaration
  opts in to any caller is served there; every other is refused by name.
  What such a caller sends is a proposal only: kept in Haliwell's proposal
  journal under the caller's peer identity, read back by the cell, and
  committed through the storage owner when x0kd answers. x0kd keeps its
  authority. This is the CLI carve-out of Q2, for operations meant for any
  caller. First consumer: the hook advancing a session's delivery frontier
  while x0kd is down (`sessions.delivered { session, ids }`). Slice S11.

The storage answer stands inside the decision of 2026-10-19, one writer
per store with the storage owner mandatory: every write goes through the
owner's interface, which serializes it, and per-data serialization (a
leased area under its cog incarnation) sits above that, never beside it. Writers per
kind of data would be an amendment, brought to the operator only if Sync's
storage-edge assessment (`0de516c3`) proposes them.

- **The name (2026-10-25).** The execution host is named Haliwell: the
  process `x0k-haliwell`, the library `Haliwell`. Haliwell is a medieval
  spelling of "holy well" (Old English *hālig*, holy, and *wella*, well).
  A process is a spell, a working; a servitor is
  one kind of spell, a summoning; Haliwell is the hallowed ground where
  workings are cast and summoned things are kept. "Servitor in Gallowglass
  running on Haliwell." Surveyed before choosing
  (`principle:one-meaning-per-domain`): no ontology term, Rust
  declaration or corpus document uses the word. Its concept already had
  names, kept as they are: "execution host" (`process-topology`) for the
  role, and `x0k:SharedRuntimeHost` for the shared mechanisms the host
  runs, which name no process. Weighed and set aside: Mill (Scala's build
  tool), Athanor (an alchemical furnace holds material, not a working
  servant), Hob (a hob is itself a spirit, so a servitor, not its ground),
  Ward, Temenos (a banking-software company), and the common spelling
  Halliwell (a surname).

## Open questions

- **The storage owner's placement** (`0de516c3`) does not block the host:
  the storage interface takes either backing.
