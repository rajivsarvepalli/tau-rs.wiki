# Tau

**Tau is a coding agent that lives in your terminal.** You ask for things like "explain this repo",
"add tests" or "fix this stack trace"; Tau reads files, edits code, runs commands, and keeps a
durable history of the session while it shows you what it is doing.

This repository is a rewrite in Rust of [Tau](https://github.com/huggingface/tau), which is written
in Python. It keeps the design and the principles, fixes a number of the Python version's open
issues, and changes a few things where Rust or hindsight made a better choice possible.

## Where the documentation lives

There are two sets of pages, and they do different jobs:

| Where | What it is | When to use it |
|---|---|---|
| **This wiki** | Task-shaped guides: what to do when you want a thing done, or when something broke. | Start here when you are new, or when a message surprised you. |
| **[`docs/` in the repository](https://github.com/rajivsarvepalli/tau-rs/tree/main/docs)** | The reference: every command, flag, setting, key, event, file and RPC method, held to the code by tests. | Come here for the exact form of something, or when you are changing Tau. |

The reference is what is true: its pages are checked by tests in
[`crates/tau-coding/tests/docs.rs`](https://github.com/rajivsarvepalli/tau-rs/blob/main/crates/tau-coding/tests/docs.rs)
and its siblings, which verify that every documented option exists and that every existing option is
documented. The wiki is written to be read in one sitting and points there for detail. Where the two
disagree, the reference is right and the wiki has a bug — please say so.

## Choose your way in

- **I want it running.** [Getting started](Getting-Started): build, connect a provider, first
  session, and how to check the result.
- **I want to use it well every day.** [Everyday use](Everyday-Use): talking to a run that is already
  going, finding what scrolled past, images and files in the prompt, running shell commands yourself.
- **I want concrete things to ask for.** [Recipes](Recipes): reviewing a diff, fixing a failing test
  without guessing, keeping a backlog, coming back to last week's work, a weekly summary from cron.
- **I want to come back to old work.** [Sessions and history](Sessions-and-History): names, resume,
  going back to an earlier point, retrying an answer, forking, exporting, and what it all cost.
- **A provider will not connect, or a login is stuck.** [Providers, logins and network](Providers-Logins-and-Network):
  saved keys versus environment keys, what happens when there is no browser on this machine, proxies.
- **The conversation is getting long.** [Context and compaction](Context-and-Compaction): what the
  meter means, when Tau summarizes on its own, and how to stop it doing that.
- **I want Tau to know my project's rules.** [Customising Tau](Customising-Tau): `AGENTS.md`, skills,
  prompt templates, themes, and which files load only from a project you trust.
- **I want to write my own tool or command.** [Extensions](Extensions): what an extension can hook,
  how it gets compiled in, and the worked examples in the repository.
- **I want to drive Tau from a script, a pipe or another program.** [Automation](Automation-and-Scripting):
  print mode, the JSON event stream, exit statuses, and RPC over JSON lines.
- **Something failed and I have the message.** [Troubleshooting](Troubleshooting): organised by the
  sentence you saw, not by the feature it belongs to.
- **I want to read the code.** [Architecture](Architecture): the five crates, what each owes the
  others, and where to start reading.
- **I want to change Tau.** [Contributing](Contributing): the gates a change has to pass, and the
  house rules for documentation.
- **A term is doing work I did not expect.** [Glossary](Glossary).

## The short version of how it is built

```text
tau (the command) ─▶ tau-tui ─▶ tau-coding ─▶ tau-agent ─▶ tau-ai
```

`tau-ai` translates a vendor's API into one event stream. `tau-agent` runs the loop: send the
conversation, run the tools the model asks for, repeat. `tau-coding` is the application — tools,
providers, sessions on disk, project instructions, compaction, extensions, RPC. `tau-tui` draws it.
`tau-cli` is the `tau` command.

The boundary that matters: the harness is a reusable brain, `CodingSession` is a coding-agent
environment, and the interface is one possible frontend. The core knows nothing about terminals,
which is why there are three frontends already — interface, print mode, RPC — and nothing stops you
writing a fourth.

## Status

Version 0.5.0, MIT licensed. The workspace builds and its tests pass on Linux, macOS and Windows; the
interface itself has been driven by hand on macOS only, which the
[upstream notes](https://github.com/rajivsarvepalli/tau-rs/blob/main/docs/upstream.md) say plainly
rather than glossing over.
