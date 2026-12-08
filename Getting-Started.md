## What you need

A recent Rust toolchain. Tau builds on current stable — 1.100 as I write this — and the manifests
declare 1.89 as the minimum, though no release older than 1.97 has been tried. Nothing else is
required: no Node, no Python, no database.

## Build it

```bash
git clone https://github.com/rajivsarvepalli/tau-rs
cd tau-rs
cargo build --release
```

The binary is `target/release/tau`. To put it on your path:

```bash
cargo install --path crates/tau-cli
```

Check it ran:

```bash
tau -v          # tau 0.5.0
tau doctor      # paths, configuration, credentials, sessions, extensions
```

`tau doctor` is the first thing to reach for whenever Tau misbehaves. It reads configuration and
counts sessions; it never sends a network request, so its silence about connectivity is not evidence
of connectivity.

## Connect something that answers

Tau needs a model to talk to. Four ways, in the order most people use them:

```bash
tau login                                  # choose a provider; log in or paste a key
tau login anthropic                        # or name it: a Claude subscription login
tau login local --url http://localhost:11434/v1 --model qwen3-coder
export ANTHROPIC_API_KEY=...               # or use the environment
AWS_PROFILE=dev tau --provider bedrock     # or AWS credentials, for Amazon Bedrock
```

`tau login` with no provider lists what is available and offers **add**, which connects any
OpenAI-compatible endpoint — local or hosted — by asking for its URL, its model ids and an optional
key. `tau providers` shows every provider, the environment variable it reads, and whether it is ready
to use right now.

Where each kind of credential is stored, and the order they are tried in, is under
[Providers, logins and network](Providers-Logins-and-Network). Account logins for OpenAI Codex,
Anthropic and GitHub Copilot are the ones that open a browser; if you are on a machine where that
does not work — WSL2, a container, an SSH session — read
[the login section](Providers-Logins-and-Network#when-there-is-no-browser-here).

## Ask for something

```bash
cd my-project
tau
```

Type a request and press Enter. Tau streams its answer; when it wants to read a file, edit one or run
a command, you see the call and its result as they happen.

Five things worth trying in the first ten minutes:

| Type | What happens |
|---|---|
| `/help` | Every command, including any added by extensions. |
| `@src/` | Completes a file or directory of the project. Keep typing to narrow it. |
| `!git status` | Runs a shell command yourself and shows the model its output. `!!git status` keeps it out of the model's context. |
| `/model` | Choose another model. Tab filters to your favorites; Space marks one. |
| Esc | Interrupts the run. The tool calls that were in flight get results that keep the conversation valid. |

While Tau is working you can keep typing: **Enter** sends a *steering* message, which the agent reads
after its current step, and **Alt+Enter** queues a *follow-up* to run when it would otherwise stop.
That is the single biggest difference between using an agent and watching one. See
[Everyday use](Everyday-Use).

## Without the interface

```bash
tau -p "summarize the last commit"          # answer once and exit
tau -p --mode transcript "run the tests"    # stream the answer; tool calls go to stderr
tau -p --mode json "list TODOs" | jq .type  # every event as a JSON line
git diff | tau -p "review this"             # what is piped in goes before the prompt
tau -p -o notes.md "write up what we did"   # write the answer to a file instead of printing it
```

Scripts care about exit statuses and about not having a terminal; those are covered in
[Automation and scripting](Automation-and-Scripting).

## Come back later

Every session is saved as one append-only JSONL file under `~/.tau/sessions/`.

```bash
tau -c                 # continue the last session of this directory
tau -r 4f2a            # resume by id — a unique prefix is enough, or use its name
tau sessions           # list this directory's sessions (--all for every project)
tau sessions --query "rate limiter"   # find sessions by what was said in them
tau usage              # what the saved sessions spent, by model, day or project
```

Inside Tau, `/resume` shows the list and `/tree` goes back to an earlier point of the current
conversation without deleting anything. [Sessions and history](Sessions-and-History) covers naming,
branching, forking, exporting, archiving and deleting.

## Next

- [Everyday use](Everyday-Use) once you want to work *with* a running agent rather than wait for it.
- [Customising Tau](Customising-Tau) to give it your project's rules and your own keyboard.
- [Troubleshooting](Troubleshooting) when a message stops you.
