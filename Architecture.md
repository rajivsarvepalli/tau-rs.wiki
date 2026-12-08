Five crates, each with one job, each readable alone. The dependency arrows point one way and the compiler
enforces them: `tau-coding` cannot see the terminal, and `tau-agent` cannot see Tau's files on disk.

```text
tau (the command) ─▶ tau-tui ─▶ tau-coding ─▶ tau-agent ─▶ tau-ai
```

## What each one is

| Crate | Its one job |
|---|---|
| `tau-ai` | Translate a vendor's API into one provider-neutral event stream. Nothing about agents, tools that run, sessions or terminals. |
| `tau-agent` | The portable brain: messages, tools, events, the agent loop, the harness, session primitives. |
| `tau-coding` | The coding agent as an application: the four tools, providers and models, project instructions, skills, sessions on disk, compaction, extensions, RPC. |
| `tau-tui` | The interactive interface. One frontend among others, holding no session logic. |
| `tau-cli` | The `tau` command: which frontend to start, and the housekeeping commands. |

The boundary that matters is three names:

```text
AgentHarness  = reusable brain
CodingSession = coding-agent environment
the interface = one possible frontend
```

## Events are the contract

Providers, renderers, the interface, RPC clients and extensions all meet at one typed event stream. A run
emits: a message started, text or thinking arriving, a tool call starting and finishing, a turn ending, the
run settling. The agent draws nothing and calls back into no user interface — if you can read the events,
you can build a frontend, which is why there are three already.

Two shapes of the same stream are worth understanding early:

- Every block event carries a snapshot of the message so far. In a process that is free (reference counted,
  copy on write). In JSON it would make one response's output grow with the square of its length, so the
  snapshots are left out of the serialized form: `--mode json` streams deltas and ends with the whole
  message.
- A provider failure is an `error` *event*, not a Rust error, once the stream has started. Every consumer
  handles a failure the way it handles a success.

The full list is in
[events](https://github.com/rajivsarvepalli/tau-rs/blob/main/docs/reference/events.md), and the mechanics
of one streamed response — the builder, the driver, what is retried and what is refused — are in
[providers, from the inside](https://github.com/rajivsarvepalli/tau-rs/blob/main/docs/internals/providers.md).

## The loop

`tau-agent` runs the loop: send the conversation and the tool definitions to the model, run the tools it
asks for, append the results, repeat until the model stops or something ends the run. A turn is one model
request and the tool calls it asked for.

- **Tools in one step run together**, and their results are handed back in the order they were asked for.
  `write` and `edit` on the same file take turns, so two calls cannot interleave into a corrupted file.
- **Steering and follow-up queues** are part of the loop, not the interface: a message read after the
  current step, and a message run when the agent would otherwise stop. An interrupt ends the run and gives
  queued messages back.
- **Arguments are checked against the schema before the tool runs.** A call that does not fit gets an error
  naming what is wrong, and the model tries again; the tool never sees it.
- **A tool can end the run** — that is how a structured final answer works.
- **Stop conditions**: the model stops, a tool ends the run, the turn or time limit is reached, or you
  interrupt.

Details, including cancelling cleanly and what the loop deliberately does not do, are in
[the agent loop](https://github.com/rajivsarvepalli/tau-rs/blob/main/docs/internals/agent-loop.md).

## Sessions on disk

One append-only JSONL file per session: a header, then entries, each naming its parent — which is why the
history is a tree and nothing is rewritten. Entry kinds are message, custom message, model change, thinking
level change, compaction, branch summary, label, session info, and extension-defined custom entries. Going
back adds a branch; compaction adds a summary entry that says "read this instead of what came before",
leaving the earlier messages in the file.

Saving is resilient by design: a file that cannot be written is reported once, and what could not be
written is appended in order when writing works again, with a final attempt at close. A session storage of
your own is possible — the trait is public and there is a `check_storage` conformance test an implementation
can be run against.

The format, the lock files and what shares a home with the Python version are in
[files on disk](https://github.com/rajivsarvepalli/tau-rs/blob/main/docs/reference/files.md).

## The extension runtime

Extensions are Rust crates compiled into the binary, which is what lets a tool be an ordinary typed
function with no process boundary. The runtime gives them registrations (tools, commands, providers, prompt
sections, renderers, a widget above the input), hooks (`on_event`, `on_input`, `before_tool_call`,
`after_tool_call`, `transform_context`, `on_key`), a bridge for asking the person, and access to the session
— including opening a child session with fewer tools and the parent's trust decision.

Two rules come from watching what breaks: an extension can block a tool call with a reason the model reads,
but cannot rewrite its arguments, because a guard that quietly edits what the model asked for is not
auditable; and a hook that does not return is not waited on forever, so a slow `agent_settled` costs that
extension its turn rather than the session's.

## Frontends

`tau-tui` holds no session logic: keys go to `App`, `App` calls `CodingSession`, events come back and become
transcript items and then pixels. `tau-cli` parses the command line and starts one of three frontends over
the same session — interface, print mode, RPC — plus the housekeeping commands, `tau login` and
`tau install`.

Failure is treated as a UI concern: a panic in a part the rest can live without is reported where it
happened and the session continues, the terminal is given back before anything is printed on leaving, and
the exit codes distinguish an interrupt from a failure from a closed terminal.

## Using it as a library

The harness is the reusable part; a whole coding session is `CodingSession`:

```rust
use futures_util::StreamExt;
use tau_agent::{AgentHarness, AgentHarnessConfig, AgentMessage};

let harness = AgentHarness::new(AgentHarnessConfig::new(provider, "my-model", "You are a helpful coding agent."));
let mut events = harness.prompt(AgentMessage::user("Explain this package"))?;
while let Some(event) = events.next().await {
    println!("{}", event.kind());
}
```

Runnable versions of both are in
[`crates/tau-agent/examples`](https://github.com/rajivsarvepalli/tau-rs/tree/main/crates/tau-agent/examples)
and
[`crates/tau-coding/examples`](https://github.com/rajivsarvepalli/tau-rs/tree/main/crates/tau-coding/examples),
and [writing a frontend](https://github.com/rajivsarvepalli/tau-rs/blob/main/docs/internals/custom-frontend.md)
builds one from the same pieces. The code shown above is the crate's own documented example, kept
identical by a test.

## Where a feature goes

| If it is about | It belongs in |
|---|---|
| A vendor's wire format | `tau-ai` |
| How any agent loops, calls tools, or stores a conversation | `tau-agent` |
| Coding, files on disk, models and their settings, when things happen | `tau-coding` |
| How it looks or which key does it | `tau-tui` |
| Flags and commands of the `tau` program | `tau-cli` |
| Something only you want | An [extension](Extensions) |

## Read next

- [Concepts](https://github.com/rajivsarvepalli/tau-rs/blob/main/docs/concepts.md) — the five ideas in
  three paragraphs each.
- [Architecture](https://github.com/rajivsarvepalli/tau-rs/blob/main/docs/internals/architecture.md) and
  [design principles](https://github.com/rajivsarvepalli/tau-rs/blob/main/docs/internals/design-principles.md)
  in the repository.
- [The build journal](https://github.com/rajivsarvepalli/tau-rs/blob/main/dev-notes/README.md) — how it was
  built, phase by phase, including the reasoning behind individual decisions.
