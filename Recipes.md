Small, complete things people actually ask Tau to do, with the parts that make them work. Every command
here is real; the flags are in the
[command line reference](https://github.com/rajivsarvepalli/tau-rs/blob/main/docs/reference/cli.md) and the
commands in the [slash-command reference](https://github.com/rajivsarvepalli/tau-rs/blob/main/docs/reference/slash-commands.md).

## Understand a repository you just cloned

```bash
tau "explain this repository: what it is for, how it is built, where the entry points are"
```

Then make what it learned stick, so the next session starts knowing:

```bash
tau "/skill:commit"                     # if you keep a skill for it; /skills browses them
```

Ask for an `AGENTS.md` at the end of the first session and Tau will write one from what it read — but
review it: a file it inferred can be confidently wrong, and that file becomes instructions for every
future run. `--no-approve` keeps an untrusted repository's own instructions out while you look.

## Review a diff

```bash
git diff | tau -p "review this for correctness, missing tests, and anything that looks like a footgun"
tau "review the change on this branch against main, and tell me what you would ask the author to fix"
```

Piped input goes before the prompt. For a review you want to keep, `-o review.md` writes the answer to a
file, and it will not overwrite one that already exists unless you say `--force`.

## Fix a failing test without guessing

```bash
cargo test 2>&1 | tau "here is the failure: fix the cause, not the assertion"
```

The useful steering move mid-run: **Enter** with `the assertion is right — the code is wrong`, which the
agent reads after its current step rather than as a new request.

## Work in a backlog

Queue the things you think of while it is busy, in the order you thought of them:

```text
/later add a regression test for the empty-token case
/later update the changelog
/later                   # what is waiting
/later run 2             # start one now
```

Each runs as its own run when the session is quiet, oldest first, one per settle. They are written to the
session file, so a prompt handed in before you close Tau is still waiting when you come back. `/fork`
copies the conversation but not the obligations: the fork says how many are waiting in the origin session
and runs none of them.

## Leave a long command running

`bash` waits, which is usually right. When it is not — a dev server, a watch build, a container image —
the `background` example gives `bg_start`, which answers with an id at once, and `bg_output`, `bg_wait`,
`bg_stop` and `bg_list` to read it, wait for it, stop it and see what is going.

## Plan before it touches anything

The `plan-mode` example adds `/plan`. While it is on, `write` and `edit` are held back with a reason the
model reads, and a `bash` command is announced before it runs. Good for a change you want to see the shape
of before any file moves.

## Come back to last week's work

```bash
tau sessions --query "oidc refresh"          # find it by what was said in it
tau -r "auth rework"                          # open it by the name it was given
tau usage --by day --days 14                  # what the last fortnight cost, per day
```

Inside a session, `/find <words>` searches *this* conversation and jumps to the thing that said it —
including collapsed tool output and thinking, which the scrollback has already folded away.

## Keep the guard rails you want

| Want | How |
|---|---|
| Secrets out of the model's reach | the `keep-secrets` example, which holds back reads of `.env`, private keys and saved logins |
| Hard-to-undo commands asked first | the `permission-gate` example |
| Certain paths untouched | the `hands-off` example, with `.tau/pins` or `/pin` |
| A spending ceiling per session | the `budget` example: `/budget $2.50` |
| Nothing overwritten unread | the `seen-before-write` example |
| An undo for file changes | the `checkpoints` example: `/undo` |

None is on by default, and `tau extensions` tells you what is actually in the binary you are running.

## A weekly summary, from cron

```bash
cd ~/work/project
tau -p --mode text "/compact focus on decisions and open questions" > week.md
tau sessions --json | jq -r '.[0].id'      # the newest session of this directory, machine-readable
tau export "$(tau sessions --json | jq -r '.[0].id')" summary.html
```

Print mode is the scripting surface: a command run in print mode writes what it says as plain text, so
`/compact` gives you the summary itself. For a run that must not go forever, `--timeout 600` stops it at
ten minutes, saves what it had done, and exits 124. For a run that must not lose detail,
`--no-auto-compact` stops rather than summarizes.

## Build the habit

The two keys worth learning first are the ones people miss: **Enter while Tau is working** to steer, and
**`/find`** when something has scrolled past. Everything else in the interface is recoverable; those two
change how the time feels.
