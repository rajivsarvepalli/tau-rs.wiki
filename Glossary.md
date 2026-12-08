Words that do work in Tau's documentation and error messages, in one place. Where a term has a page, the
page is linked.

**agent loop** — the cycle of model request, tool calls, tool results, repeated until something ends the
run. One cycle is a *turn*.

**AGENTS.md** — a project instruction file: Markdown read into the system prompt so the agent knows how the
project works. A directory with none may have a `CLAUDE.md` instead.

**append-only** — the property of a session file that makes history trustworthy: entries are added, never
edited or deleted, so every branch, summary and discarded answer is still in the file.

**before_tool_call / gate** — the extension hook that can refuse a tool call. It returns a reason the model
reads as the result of its own call. A gate can block; it cannot rewrite the arguments.

**branch** — a path through the session tree. Going back to an earlier point (`/tree`) starts a new branch
rather than deleting the old one.

**branch summary** — the entry written when the model is pointed at an earlier point: what the branch it
left did, so a later reader is not surprised by work that is in the file but not in the current path.

**catalog** — the data describing providers and models: protocol, base URL, model list, context window,
thinking levels, prices. Shipped, cached from a public refresh, or added in `config.toml`; a model that
appears nowhere in it can still be used if you name it.

**compaction** — replacing the older part of a conversation with a summary the model reads instead. It adds
an entry; it does not rewrite the file.

**context window** — how much a model can read at once. Everything counts: system prompt, tool definitions,
conversation. Tau reports how full it is, and where the window's number came from.

**CodingSession** — the coding-agent environment: tools, session file, model, instructions, compaction,
extensions, RPC. The harness plus an environment.

**custom message / custom entry** — content an extension adds to the conversation, with a renderer the
interface can use. A shell command the person ran is its own kind of message (`bashExecution`), not a
custom one.

**done reason** — why a response ended normally: `stop`, `length` or `tool_use`, mapped from whatever the
vendor called it. An abnormal end is `aborted` or `error`, and the difference survives into the session.

**entry** — one line of a session file: a message, a model change, a compaction, a label, a rename, an
extension's own record. Each names its parent.

**event** — a typed note that something happened, emitted on the stream every frontend and extension reads.

**extension** — a Rust crate compiled into the binary that adds tools, commands, prompt text, providers,
renderers, widgets, keys and hooks. Not loaded at runtime, so opening a repository cannot add code.

**follow-up** — a message queued with Alt+Enter to run when the agent would otherwise stop. Belongs to the
run that is going.

**fork** — a copy of the conversation into a new session. It copies the conversation, not the obligations:
prompts queued with `/later` stay with the session that asked for them.

**harness (AgentHarness)** — the reusable loop: configuration, provider, model, prompt, events. It knows
nothing about terminals or files on disk.

**label** — a bookmark on one entry, added with `/label`. Labels are searchable from the session listing.

**leaf** — where the conversation currently is, in the tree. Going back moves the leaf; it does not remove
what was above it.

**name (of a session)** — a short human label, generated from the first message unless turned off. Sessions
can be resumed by name, and a name fitting two sessions is refused with both ids rather than settled by the
clock.

**provider** — a service that serves models: Anthropic, OpenAI, Bedrock, a llama.cpp server, an
OpenAI-compatible endpoint of your own.

**prompt template** — a Markdown file whose name is the slash command that sends it, with argument
placeholders. A template cannot shadow a built-in or extension command.

**reasoning / thinking level** — how much the model is asked to think: `off`, `minimal`, `low`, `medium`,
`high`, `xhigh`, `max`, for models that have levels. The coding layer resolves a level into a `Reasoning`
value, so adapters never see levels or catalogs.

**RPC** — the JSON-lines protocol for driving a session from another program: commands in, one response each,
events streaming out.

**settle (`agent_settled`)** — the moment a run has nothing left to do, including any extension hook that was
still finishing. Queued `/later` prompts run on a settle, one per settle.

**session** — one conversation, one file, one tree. Saved under `~/.tau/sessions/` unless you said
`--no-session`.

**skill** — a directory with a `SKILL.md`, offered to the model when the task calls for it, loaded from your
own or the project's directories. Can be marked never-offered, in which case only you invoke it.

**steering** — a message sent with Enter while the agent is working, which it reads after its current step.

**trust** — the decision about whether a project's own files are *loaded*: instructions, skills, templates,
system-prompt files, themes. Not a sandbox: it decides what the agent reads at startup, not what its tools
can reach afterwards.

**usage** — what the provider reported for one response: fresh input, output, cache reads and writes, and
sometimes reasoning tokens. Absent is not zero. Cost is those figures priced with the catalog the running
`tau` has, and across session files a response is counted once however many copies carry it.

**window source** — which of the three possible answers to "how big is this model's context" is in force:
the provider's report, the catalog, or the assumed 128k. `/session` names it, because the difference changes
when compaction happens.

---

Not here but related: [concepts](https://github.com/rajivsarvepalli/tau-rs/blob/main/docs/concepts.md) in the
repository for the five ideas these terms build on, and the
[reference](https://github.com/rajivsarvepalli/tau-rs/blob/main/docs/reference/events.md) for the exact
spelling of every event, entry and command.
