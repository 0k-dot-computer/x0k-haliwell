# What a caller of the native shell is told

```turtle folio:document
implementation:platform\/runtime-native-outcomes a x0k:Implementation ;
    x0k:status "draft" ;
    x0k:summary "Why a caller of the native shell was told no outcome for its input, by name, and the shell's withdrawal of the answers given under a request's id: asked of the machine on its task, refused by name or written at once." ;
    x0k:concerns "shared-runtime", "native", "withdrawal" ;
    x0k:cites implementation:platform\/runtime-native,
        implementation:platform\/runtime-answers-withdrawn ;
    x0k:motivatedBy intent:7ee609d0-cb16-17e5-26d5-dfafb7568227 ;
    folio:tangleCrate "crates/x0k-runtime-native" ;
    folio:tangleRoot "src/outcome.rs" .
```

A caller gives the native shell (`x0k:implementation/platform/runtime-native`)
an input under its own id and waits for the cog's reply. When none comes,
it is told why, by name: the reply did not come in time, the shell or the
cog stopped, the reply cannot be read back, the cog ended before replying,
another cog holds the id, the answers under the id were withdrawn, or a
sealed call's request could not be sealed.

<a name="chunk-outcome-none"></a><sub>[`src/outcome.rs`](../../crates/x0k-runtime-native/src/outcome.rs) · `#outcome-none`</sub>

```rust {#outcome-none}
/// Why a caller was told no outcome for its input.
#[derive(Debug, Clone, PartialEq, thiserror::Error)]
pub enum NoOutcome {
    /// The cog did not reply within the caller's deadline, so the input's
    /// outcome is unknown. It stands with the cog, which answers it under
    /// its id if it replies.
    #[error("the cog did not reply within {0:?}; the input's outcome is unknown")]
    TimedOut(Duration),
    /// The shell stopped before the cog replied.
    #[error("the shell stopped before the cog replied")]
    Stopped,
    /// The cog the input was given to stopped without ending, for the
    /// reason given, as a resume that cannot read an answer again does.
    /// Whether it acted is unknown. The input stands with it, and a later
    /// process that resumes it answers it under its id.
    #[error("stopped: {0}; the input's outcome is unknown, and it stands with the cog")]
    CogStopped(String),
    /// The cog replied to the input under this id, and the row holding
    /// that reply cannot be read back, for the reason given: the call was
    /// answered, and its answer is lost.
    #[error("the input was answered and its reply cannot be read back: {0}")]
    ReplyUnreadable(String),
    /// The cog that heard the input under this id ended without replying,
    /// so whether it acted on it is unknown. No other cog hears it.
    #[error("the cog it was given to ended before replying ({0:?}): whether it acted is unknown")]
    Ended(Ended),
    /// Another cog, not one the cog it was given to stands for, holds the
    /// input's id: it is refused, and the cog never hears it.
    #[error("the input {id} was given to {}, and {}, which it does not stand for, holds that id", .given.as_str(), .heard_by.as_str())]
    HeardElsewhere { id: String, given: CogId, heard_by: CogId },
    /// The answers given under this id were withdrawn
    /// (`x0k:implementation/platform/runtime-answers-withdrawn`): the input
    /// is refused, and no cog hears it again.
    #[error("the answers given under {0} were withdrawn; it is refused")]
    Withdrawn(String),
    /// The input is a sealed call whose request could not be sealed under
    /// the call's key, for the reason given: it was not taken, and no cog
    /// heard it (`x0k:implementation/platform/runtime-sealed-calls`).
    #[error("the sealed call {id} could not be sealed under its key ({why}); it was not taken")]
    Unsealed { id: String, why: String },
    /// The cog replied that the call failed: `Refused`, nothing it asked
    /// happened; `Unknown`, something it asked may have.
    #[error("{0}")]
    Failed(x0k_runtime::Failed),
}
```

## Withdrawing answers

The shell asks the machine on its own task, as it asks an evolve. The
machine refuses by name or writes a withdrawal row for each id at once
(`x0k:implementation/platform/runtime-answers-withdrawn`). The shell answers
`Ok` only once every row it wrote is durable: it waits on the journal's
commit through `MachineJournal::wait_durable`, the same wait that carries
out every `Command::WaitDurable`, so a withdrawal a caller was told of
survives a crash.

<a name="chunk-outcome-withdraw"></a><sub>[`src/outcome.rs`](../../crates/x0k-runtime-native/src/outcome.rs) · `#outcome-withdraw`</sub>

```rust {#outcome-withdraw}
impl Shell {
    /// Withdraw the answers under each of `ids` from whichever of `cogs`
    /// heard it, or a running cog of them in an ended one's place: `Ok` once
    /// every row written is durable and every sealed call's key destroyed.
    /// Refused by name with nothing written, or, once written, told the
    /// rows were not made durable (`NotDurable`) or which cogs' destroys
    /// were refused (`NotErased`). Asked again, an id already withdrawn
    /// writes nothing and its sealed call's key is destroyed again.
    pub async fn withdraw_answers(&self, cogs: Vec<CogId>, ids: Vec<String>) -> Result<(), WithdrawRefused> {
        let (reply, answer) = oneshot::channel();
        let _ = self.inputs.send(Input::Withdraw(cogs, ids, reply));
        answer.await.unwrap_or(Err(WithdrawRefused::Opening("the shell stopped".into())))
    }
}

/// `recorded`, with the digest `edge` gives a returned answer beside it,
/// under `answer_digest`, when it gives one: what the machine records an
/// answer by reference under and checks a re-read with.
pub(crate) fn with_answer_digest(edge: &dyn EdgeHandler, tag: &Tag, outcome: &AttemptResult, recorded: Option<Datum>)
    -> Option<Datum> {
    let AttemptResult::Returned(answer) = outcome else { return recorded };
    let Some(digest) = edge.answer_digest(tag, answer) else { return recorded };
    let mut beside = match recorded {
        Some(Datum::Map(fields)) => fields,
        None => std::collections::BTreeMap::new(),
        Some(other) => return Some(other),
    };
    beside.insert("answer_digest".to_string(), Datum::Text(digest));
    Some(Datum::Map(beside))
}

/// The rows a withdrawal's commands wait to be durable, by cog.
pub(crate) fn durable_waits(commands: &[Command]) -> Vec<(CogId, Position)> {
    commands.iter().filter_map(|command| match command {
        Command::WaitDurable { cog_id, position } => Some((cog_id.clone(), *position)),
        _ => None,
    }).collect()
}

/// Wait until each of `waits` is durable in `store`: `Ok` once all are.
pub(crate) fn made_durable(store: &MachineJournal, waits: Vec<(CogId, Position)>) -> Result<(), WithdrawRefused> {
    for (cog_id, position) in waits {
        if store.wait_durable(&cog_id, position).is_err() || store.durable(&cog_id).is_none_or(|upto| upto < position) {
            return Err(WithdrawRefused::NotDurable(cog_id));
        }
    }
    Ok(())
}
```

<a name="chunk-outcome-module"></a><sub>[`src/outcome.rs`](../../crates/x0k-runtime-native/src/outcome.rs) · `#outcome-module` · assembles [outcome-none](#chunk-outcome-none) · [outcome-withdraw](#chunk-outcome-withdraw)</sub>

```rust {#outcome-module file="src/outcome.rs"}
//! What a caller of the native shell is told when its input has no outcome,
//! and the shell's withdrawal of answers
//! (`corpora/x0k/implementation/platform/runtime-native-outcomes.md`).
use std::time::Duration;

use tokio::sync::oneshot;
use x0k_journal::{CogId, Durability};
use x0k_runtime::answers_withdrawn::WithdrawRefused;
use x0k_runtime::ids::Position;
use x0k_runtime::machine::Command;
use x0k_runtime::ids::Tag;
use x0k_runtime::row::{AttemptResult, Ended};
use x0k_runtime_contract::Datum;

use crate::{EdgeHandler, Input, MachineJournal, Shell};

<<outcome-none>>

<<outcome-withdraw>>
```
