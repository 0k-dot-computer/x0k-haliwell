# Session records: where a hosted session's opening and end are reported

```turtle folio:document
implementation:platform\/session-records a x0k:Implementation ;
    x0k:status "draft" ;
    x0k:summary "The one sink a hosted session's opening and end are reported through, whatever hosts it: SessionRecords is told a session opened, by handles only (the session, its runtime, its account, its folder as asked), and how it ended (closed, its holder dropped, finished, or faulted). NoRecords reports nothing, for a reporter with nowhere to report." ;
    x0k:concerns "sessions", "host-interface" ;
    x0k:cites implementation:platform\/runtime-contract ;
    folio:tangleCrate "crates/x0k-runtime-contract" ;
    folio:tangleRoot "src/session_records.rs" .
```

A hosted session is reported through one sink, `SessionRecords`, whatever
hosts it: the agent edge, a REPL host or a servitor drive. The host that
holds it binds the sink to the session's record
(`x0k:design/sessions-directory`), which has one writer, the runtime that
owns the session (`x0k:design/session-manifest` §6). A reporter names what it
holds as handles: the session, the runtime that runs it, the account it runs
as, and the folder it runs in as it was asked. Who asked and when are the
host's to stamp, since the sink is told as the session opens and as it ends.
A reporter with nowhere to report holds `NoRecords`.

A unit's agent session is opened by an edge, for a walk its host holds. Who
opened that walk is the host's to say, so the edge asks the host through
`WalkOpeners`, a typed path beside the sink: `walk_of` answers the walk a
cog is, as `WalkOpened` (the name the host assigned the walk session, the
grant it was opened under, and its opener, judged against that grant's
openers as the host holds them when it is asked), and `admits` judges an
opener an earlier opening recorded. Both refuse by name: `OpenerRefused`
says why an opener may not open under a grant, and `WalkUnnamed` why a cog
is no walk the host names. A session
re-entered records its first opener as `opener` and the walk that asked as
`re_entered_by`; a record written before there was one reads as a first
opening.

<a name="chunk-session-records"></a><sub>[`src/session_records.rs`](../../crates/x0k-runtime-contract/src/session_records.rs) · `#session-records`</sub>

```rust {#session-records file="src/session_records.rs"}
//! Where a hosted session's opening and its end are reported
//! (`corpora/x0k/implementation/platform/session-records.md`).
use serde::Serialize;

/// Where a session's opening and its end are reported.
pub trait SessionRecords: Send + Sync {
    /// A session opened.
    fn opened(&self, opened: &SessionOpened);
    /// A session ended.
    fn ended(&self, ended: &SessionEnded);
}

/// A session as it opened, by handles only.
#[derive(Debug, Clone, PartialEq, Eq, Serialize)]
pub struct SessionOpened {
    pub session: String,
    /// The runtime that runs it.
    pub runtime: String,
    /// The account it runs as, or empty when it runs as none.
    pub account: String,
    /// The folder it runs in, as it was asked: a root handle, or
    /// `<handle>/<relative>`.
    pub workdir: String,
    /// Who opened it under a named grant: the sender the face that asked
    /// proved, or for a unit's agent session, the one its walk names, which
    /// that grant's openers admitted. Empty for a session no grant was
    /// opened for.
    pub opener: String,
    /// The walk session that re-entered it, by the name its host assigned:
    /// set when this opening is a re-entry of a unit's agent session, and
    /// absent on a first opening. It says who asked, never who may: the
    /// authority of a re-entered session stays its `opener`.
    #[serde(skip_serializing_if = "Option::is_none")]
    pub re_entered_by: Option<String>,
}

/// How a session ended.
#[derive(Debug, Clone, PartialEq, Eq, Serialize)]
pub struct SessionEnded {
    pub session: String,
    pub reason: SessionEnd,
}

#[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize)]
#[serde(rename_all = "snake_case")]
pub enum SessionEnd {
    /// It was closed.
    Closed,
    /// Its holder was dropped with it open.
    EdgeDropped,
    /// It ended on its own, its program done.
    Finished,
    /// It ended on a fault, or on spending its budget.
    Faulted,
}

/// A walk session as the host holding it says it.
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct WalkOpened {
    /// The walk session's name, as its host assigned it.
    pub session: String,
    /// The grant it was opened under.
    pub grant: String,
    /// Who opened it, whom that grant's openers admit.
    pub opener: String,
}

/// Why an opener may not open a session under a grant.
#[derive(Debug, Clone, PartialEq, Eq)]
pub enum OpenerRefused {
    /// The host holds no grant of this name.
    NoGrant(String),
    /// The grant's openers do not name `by`; an empty `by` names nobody.
    NotOpener { grant: String, by: String },
}

impl std::fmt::Display for OpenerRefused {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        match self {
            OpenerRefused::NoGrant(grant) => write!(f, "no grant is named {grant}"),
            OpenerRefused::NotOpener { grant, by } => write!(f, "{by} may not open a session under the grant {grant}"),
        }
    }
}

impl std::error::Error for OpenerRefused {}

/// Why a host names no walk for a cog.
#[derive(Debug, Clone, PartialEq, Eq)]
pub enum WalkUnnamed {
    /// No open session of the host is this cog.
    NoSession(String),
    /// The session was opened under no grant.
    Ungranted(String),
    /// The host holds no opener for the session: this process never
    /// judged one.
    NoOpener { session: String, grant: String },
    /// Its opener may not open under its grant now.
    Opener(OpenerRefused),
}

impl std::fmt::Display for WalkUnnamed {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        match self {
            WalkUnnamed::NoSession(cog) => write!(f, "no open session of this host is the cog {cog}"),
            WalkUnnamed::Ungranted(session) => write!(f, "the session {session} was opened under no grant"),
            WalkUnnamed::NoOpener { session, grant } =>
                write!(f, "the session {session} has no recorded opener under the grant {grant}"),
            WalkUnnamed::Opener(refused) => refused.fmt(f),
        }
    }
}

impl std::error::Error for WalkUnnamed {}

impl From<OpenerRefused> for WalkUnnamed {
    fn from(refused: OpenerRefused) -> WalkUnnamed {
        WalkUnnamed::Opener(refused)
    }
}

/// What a host says of the walks it holds to the edge that answers their
/// units' sessions.
pub trait WalkOpeners: Send + Sync {
    /// The walk session the cog `cog` is, its opener judged against its
    /// grant's openers now; or why the host names none.
    fn walk_of(&self, cog: &str) -> Result<WalkOpened, WalkUnnamed>;
    /// Whether `opener` may open a session under `grant` now; or why not.
    /// An empty opener never may.
    fn admits(&self, grant: &str, opener: &str) -> Result<(), OpenerRefused>;
}

/// Reports nothing.
pub struct NoRecords;

impl SessionRecords for NoRecords {
    fn opened(&self, _: &SessionOpened) {}
    fn ended(&self, _: &SessionEnded) {}
}
```
