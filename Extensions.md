An extension is a Rust crate compiled into the `tau` binary. Not a plugin, not a subprocess, not a
script picked up from a project — which is why opening a repository can never add code that runs, and why
installing one builds a binary.

## Using one

```bash
tau install ./extensions/search          # a directory
tau install https://github.com/you/tau-ext-search
tau extensions                           # what is in this binary, and what is installed
tau uninstall search
```

`tau install` builds a `tau` that includes the extension and puts it at `~/.tau/bin/tau`. The stock
binary starts that one when it exists, so the command on your path changes under you — quietly, on
purpose. `tau extensions` answers "what do I have?" twice: what is in *this running* binary, and what is
installed and built for which version. To keep the stock one in charge, which is what you want when the
installed binary is the thing that is broken: `TAU_NO_HANDOVER=1 tau …`.

Leaving one out of a run, without uninstalling it:

| Where | Shape | Applies to |
|---|---|---|
| `~/.tau/config.toml` | `[extensions]` `off = ["browser"]` | every project |
| `<project>/.tau/config.toml` | the same table | this project, once trusted |
| the command line | `--without-extension browser` | this run |
| the command line | `--no-extensions` | this run, all of them |

A name that matches no extension of the build is a warning at startup naming the file it came from: the
setting's whole job is removal, so a typo that removed nothing has to be visible from somewhere other than
the file itself.

## What an extension can do

**Register things**, in `register`, which runs when a session opens and again on `/reload`:

| Call | Adds |
|---|---|
| `register_tool` | A tool. One with the name of a built-in tool replaces it. |
| `register_command`, `register_command_with_details` | A slash command, with a usage line and aliases if you want them. An extension command cannot take the name of a built-in one. |
| `add_prompt_guideline`, `add_prompt_section` | A line in the prompt's guidelines; a section of the system prompt. `/system` shows where each part came from. |
| `register_provider`, `register_provider_factory` | A provider table, or your own `ModelProvider` for one's models. |
| `register_tool_renderer`, `register_message_renderer` | How one tool's call and result are drawn; how one kind of custom message is drawn. Any tool, including a built-in one. |
| `register_widget` | One line above the input, redrawn every frame. Up to four rows in all. |

**Watch and step in**, each with a default that does nothing:

| Hook | When | It can |
|---|---|---|
| `on_event` | Every session event except notices and statuses | React: count, log, show a status. |
| `on_input` | Before a prompt is sent | Leave it, rewrite it, or handle it so nothing is sent. |
| `before_tool_call` | Before a tool runs, with its checked arguments | Block it, with a reason the model reads as the result of its own call. |
| `after_tool_call` | After one | Look at the result; add a notice. |
| `transform_context` | Once per model request | Change the messages that request carries. |
| `on_key` | A key no binding claimed | Take it. It cannot take the keys that interrupt or quit. |
| `agent_settled` | A run has nothing left to do | Three seconds, and a slow one is skipped rather than holding up the next extension. |

**Reach the session**: its statistics, model, working directory, configuration and catalog, its trust
decision, its notices and status line, a question asked of the person (`select`, `select_or_type`,
`confirm`, `input` — with a typed answer accepted where it makes sense), and the ability to open a
session of its own: the parent's project and model, a conversation of its own that is not saved, and a
restricted set of tools. That last one is what a subagent is.

An extension cannot replace the main view, cannot load at runtime, and cannot rewrite a tool call's
arguments — it can block the call, which is a decision a reader can audit, and rewriting is not.

## The examples in `extensions/`

They are the reference for what an extension can be, and each is short — most are one file with their
tests.

| Example | What it adds |
|---|---|
| `hello-tool` | A tool in about twenty lines. Read this one first. |
| `prompt-section`, `sidebar-status` | Prompt text; a line in the sidebar. |
| `ask-user-question` | A tool that asks the person a question and waits. |
| `structured-output` | A run that ends with a structured answer instead of prose. |
| `search` | `search` and `find_files` over the project, plus a `/search` command; both respect the project's ignore rules and stop at a bound rather than fill the context. |
| `checkpoints` | Copies a file aside before `write` or `edit`, with `/undo` and `/checkpoints prune`. |
| `background` | `bg_start`, `bg_output`, `bg_wait`, `bg_stop`, `bg_list`: commands that keep running, answered with an id at once. |
| `plan-mode` | `/plan`: holds `write` and `edit` back while the model works out what it would do, and announces a `bash` command before it runs. |
| `budget` | `/budget $2.50 \| 2m \| off`: limits what a session may spend and holds the doing tools back when it is spent. |
| `subagents` | Asks one question of a second session with its own context, and reports what it spent. |
| `tasks` | The checklist of steps for the job in progress. |
| `changes` | `/changes`: which files this session touched, in the order they were first touched, saying which attempts failed. |
| `git-context` | Tells the model which repository it is in; `/git` and `/git diff` show the same to you. |
| `memory`, `recall` | Notes carried between sessions; finding an earlier session of any project by what was said in it. |
| `handoff` | A Markdown digest of the session, written from the record rather than summarized. |
| `format-on-write` | Runs the project's formatter on what the agent writes. |
| `seen-before-write` | Will not let a `write` cover a file the model has only partly seen, or never read. |
| `keep-secrets` | Holds back a model's read of `.env`, a private key or a saved login. |
| `permission-gate` | Holds back shell commands that are hard to undo, with a reason the model sees. |
| `hands-off` | Keeps the agent out of paths the project pins in `.tau/pins` or with `/pin`. |
| `browser` | Reads a live web page through a real headless Chrome. |

None of them is on by default: a stock `tau` has no extensions in it, and `tau extensions` says so.

## Writing one

The guide
[extensions](https://github.com/rajivsarvepalli/tau-rs/blob/main/docs/guides/extensions.md) shows the
`hello-tool` example whole — its `Cargo.toml`, its code, its test — and the code in that guide is
compiled and run by the test suite, so it cannot have drifted. Three things it states that people get
wrong on the first try:

- An extension crate exports `pub fn extension()`. `tau install` compiles a host that calls it for each
  installed crate; a crate that does not export it builds fine inside the workspace and fails only when
  someone tries to install it, which has happened here.
- Tool arguments arrive as JSON and are checked against the schema you declare before your function
  runs. Return a structured result; a `ToolError` is a message the model reads.
- `before_tool_call` can only block. There is deliberately no way to rewrite the arguments: a guard that
  quietly edits what the model asked for is not auditable.

Test one with the `testing` feature of `tau-coding`, which gives you a whole session whose model is a
script: `ScriptedSession` runs real tools and emits real events, so an extension's behaviour is checked
without a key or a network.

## Read next

- The [build journal](https://github.com/rajivsarvepalli/tau-rs/blob/main/dev-notes/README.md) records why
  each guard behaves as it does — several entries exist because a guard's first version blocked the wrong
  thing, which is the failure mode that gets an extension uninstalled.
- [Troubleshooting](Troubleshooting) covers an extension that misbehaves and how to find which one.
