The interface is one frontend. Print mode and RPC are the other two, and they speak the same events, so
anything the interface can do a script can do — including every slash command.

## Print mode

```bash
tau -p "what does this repo do"          # answer once and exit
tau -p --mode transcript "run the tests" # stream the answer; tool calls go to stderr
tau -p --mode json "list TODOs"          # every event as a JSON line
git diff | tau -p "review this"          # what is piped in goes before the prompt
```

| Mode | Standard output | Standard error |
|---|---|---|
| `text` (default) | The final answer, once, which makes it safe to capture in a variable. | Warnings and errors. |
| `transcript` | The answer as it streams. | Tool calls, their output, retries, compaction. |
| `json` | Every event as one JSON line. The first is `session_start`, carrying the session's id. | Warnings before the run. |
| `rpc` | The RPC protocol, below. | |

```bash
summary=$(tau -p "summarize the last commit in one sentence")
tau -p --mode json "list the TODO comments" | jq -r 'select(.type == "tool_execution_start") | .toolName'
```

A streaming JSON event carries the new piece, not the whole message so far — the output of one response
stays linear rather than growing with the square of its length — and the final event carries the complete
message. One exception worth knowing: a prompt that is actually a command, or that an extension answers
by itself, writes what was said as plain text in every mode and emits no events.

## Flags a script wants

| Flag | Why |
|---|---|
| `--session-id <id>` | The script knows the id it created. It is an error if the id is taken, in any project, archived or not — which is what makes it safe to name. |
| `--no-session` | Nothing written to disk. |
| `--new-session` | Says so explicitly rather than relying on there being no `-c`. |
| `-c`, `-r <id-or-name>` | Continue or resume. A unique id prefix, a name, or a path all work. |
| `--export <id> [path]` | The same as `tau export`, for a run that should end in a file. |
| `-o/--output <path>` | Write the answer to a file instead of printing it. Print mode only. An existing file is left alone unless `--force`. |
| `--timeout <seconds>` | Stop a run that is taking too long. The work done when time ran out is saved, and the exit status is 124, the one `timeout(1)` gives. Print mode only. |
| `--max-turns <n>` | Stop after this many model requests in one run. |
| `--tools read,bash`, `--no-tools` | Narrow what the agent may reach for. |
| `--system-prompt`, `--append-system-prompt` | Replace or extend the prompt for this run; text or a file, and the flag says which it took. |
| `--no-extensions`, `--without-extension <name>` | A run without extension behaviour, or with one named extension left out. |
| `--offline` | Model requests only: no discovery, no catalog refresh. |
| `--cwd <dir>` | The working directory for the session and its tools. |
| `-a` / `--approve`, `--no-approve` | Trust this project's own files for this run, or refuse them. |

## Exit status

| Status | Meaning |
|---|---|
| 0 | Success. |
| 1 | A model request failed, a command failed, or Tau could not start. The reason is on standard error. |
| 2 | The command line was not understood. |
| 124 | `--timeout` ran out, with the partial run saved. |
| 129, 130, 143 | The terminal closed, an interrupt, or the process was asked to end. The terminal is given back and the session closed first. |
| 141 | A listing was piped into something that stopped reading, as in `tau models --all \| head -3`. Tau ends quietly. A print-mode run is not ended by this, nor by a stderr nobody reads: it goes on and is saved. |

Two behaviours that exist for scripts: without a terminal, a prompt is answered in print mode, so
`tau "question" | less` works as written; and colors are written only when standard error is a terminal
and `--output` is not in play, with `NO_COLOR` turning them off regardless.

## Commands from a script

Slash commands work in print mode, which is the cheapest way to get a structured answer out of a session:

```bash
tau -p "/session"                 # model, context, totals, session file
tau -c -p "/compact keep the test failures" 
tau -p "/find rate limiter"       # search this conversation
```

A command that takes nothing refuses to be handed something, so a script that means to send prose
cannot accidentally start a new session and lose the rest of the line.

## RPC

```text
-> {"id": 1, "type": "prompt", "message": "What does this repository do?"}
<- {"type": "response", "command": "prompt", "success": true, "id": 1, "data": {"outcome": "started"}}
<- {"type": "agent_start"}
<- {"type": "turn_start"}
<- ...
<- {"type": "agent_end", "messages": [...], "willRetry": false}
<- {"type": "agent_settled"}
```

Start it with `tau --mode rpc`, with the same session flags as any other mode. A command is a JSON object
with a `type` and an optional `id`; every command gets exactly one response, and events stream between.
There are commands to prompt, steer and queue (`prompt`, `steer`, `follow_up`), to abort a run or a shell
command, to read state, messages, entries, the tree and the stats, to set the model and thinking level, to
compact, name, label, branch, fork, switch and export, and `run_command` to type any slash command.
Frontends that must ask something get `select`, `confirm` and `input`, including answers from extensions.

The full table is
[RPC in the reference](https://github.com/rajivsarvepalli/tau-rs/blob/main/docs/reference/rpc.md), and
[writing a frontend](https://github.com/rajivsarvepalli/tau-rs/blob/main/docs/internals/custom-frontend.md)
builds a small one from the same parts, in one sitting.

## Testing a script without a model

`TAU_FAKE_PROVIDER` points at a JSON script of answers and the real `tau` binary runs on it: no key, no
network, the same code path. That is how the repository's own CLI tests work.

```bash
TAU_FAKE_PROVIDER=script.json tau -p --mode json "does the harness call bash"
```

The script format — `text`, `toolCalls`, `error`, `hang`, usage figures — is described in
[testing](https://github.com/rajivsarvepalli/tau-rs/blob/main/docs/internals/testing.md), which is also
where `ScriptedSession` lives for testing an extension against a whole real session.

## Read next

- [Print mode](https://github.com/rajivsarvepalli/tau-rs/blob/main/docs/guides/print-mode.md) and the
  [command line reference](https://github.com/rajivsarvepalli/tau-rs/blob/main/docs/reference/cli.md).
- [Sessions and history](Sessions-and-History) for what a run leaves behind and how to add it up.
- [Troubleshooting](Troubleshooting) for the exit statuses seen from the other side.
