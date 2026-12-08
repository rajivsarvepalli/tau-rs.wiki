Four things make Tau yours: what it knows about your project, what it knows how to do, what it says by
default, and what the interface looks like. All of them are files you can read.

## What it knows about your project

Tau reads `AGENTS.md` files into the system prompt, so the agent knows how your project works before you
say anything — how to build it, which conventions to follow, what not to touch.

```markdown
# AGENTS.md

- Build with `cargo build`, test with `cargo test --workspace`.
- Run `cargo clippy --all-targets` before saying a change is done.
- Never edit files under `vendor/`.
```

They are read in this order, broadest first, so a file nearer your working directory can refine the one
above it:

1. `~/.tau/AGENTS.md`, then `~/.agents/AGENTS.md` — yours, for every project.
2. Every `AGENTS.md` from the project root down to where you started Tau. In a monorepo that is the
   repository's file, then each package's on the way down.
3. `.tau/AGENTS.md` and `.agents/AGENTS.md` in the directory you started Tau in.

The project root is the nearest directory above you holding `.git`. Outside a Git repository it is the
nearest directory with a project file (`Cargo.toml`, `package.json`, `pyproject.toml`, `go.mod`,
`setup.py`, `uv.lock`, `.hg`), and failing that the directory you are in. A directory with no
`AGENTS.md` may have a `CLAUDE.md` instead. The `.agents` directories are shared with other agents that
follow the same layout; when two define the same name, the later of `~/.tau`, `~/.agents`, `.tau`,
`.agents` wins.

Replace or extend the system prompt itself with files or flags:

| | Effect |
|---|---|
| `.tau/SYSTEM.md` in the project, else `~/.tau/SYSTEM.md` | Replaces Tau's system prompt. |
| `~/.tau/APPEND_SYSTEM.md`, then `.tau/APPEND_SYSTEM.md` | Added after the prompt. Both are used when both exist. |
| `--system-prompt <text-or-file>` | Wins over any `SYSTEM.md`. Instruction files, skills, the date and the working directory are still added after it. |
| `--append-system-prompt <text-or-file>` | Repeatable, for one run. |

## What it knows how to do

**Skills** are knowledge the agent picks up when a task calls for one: a directory with a `SKILL.md` in
it, named for the directory. Tau's own skills live in `~/.tau/skills/`, `~/.agents/skills/`,
`.tau/skills/` and `.agents/skills/`. A skill can say `disable-model-invocation: true`, and then it is
never offered to the model — only sent when you type `/skill:<name>`.

**Prompt templates** are prompts you send by name. The file name is the command:

```markdown
<!-- ~/.tau/prompts/review.md -->
---
description: Review a change for correctness
---
Review $1 for correctness and missing tests. Focus on: ${@:2}
```

Typing `/review src/parser.rs error handling` sends it with the arguments in place. `$1`, `$2` are
positional, `$@` and `{{ arguments }}` are all of them, `${1:-main}` has a default, and `${@:2}` slices.
A template with no placeholder gets the arguments added at the end. `/prompts` lists them;
`/edit <template> …` expands one into the input so you can change it before sending, which is what you
want for a commit message.

**Commands and tools** beyond these come from [extensions](Extensions), which are compiled in rather
than loaded — opening a repository can never add code that runs.

## Trust, which is not a sandbox

Files inside a project can tell the agent what to do, so Tau reads them only from a project you have said
you trust: instructions, skills, prompt templates, `SYSTEM.md` and `APPEND_SYSTEM.md`, and project themes.
Your own files under `~/.tau` and `~/.agents` never need a decision, and a project with none of those
files needs none.

```bash
tau trust                 # what is decided for this directory
tau trust yes             # decide it
tau -a "…"                # approve for one run
```

Inside a session, `/trust`, `/trust yes`, `/trust no`, `/trust forget`. The question shows what kinds of
files the project has and how many, without showing their content, and it opens on **Not now** so Enter
alone changes nothing; it takes no keys until the keyboard has been still for a moment, so an answer
cannot be a reflex, and Esc means the same as Not now. **Not now** saves nothing and Tau asks again next
time. **Do not trust this folder** is different: that is a saved decision, changed later with `/trust yes`
or `tau trust yes`. Outside the interface — print mode and RPC — the answer is no.

`default_project_trust` in `config.toml` is `"ask"`, `"always"` or `"never"` for projects nothing is
decided for, and a decision saved for a directory covers everything below it that has no decision of its
own. When project files are skipped Tau says so: a note in the interface, a line on standard error in
print mode, and a reason in `/resources`.

What trust decides is *loading*. Once the agent is running, its tools can reach whatever your user
account can reach — in a trusted project and in an untrusted one alike. If you want limits on what the
agent does rather than limits on what it reads, that is what the guard extensions are for:
`hands-off` keeps it out of paths you pin, `permission-gate` holds back shell commands that are hard to
undo, `keep-secrets` holds back reads of `.env` and private keys. None is on by default.

`/reload` after you change any of this; `/resources` says what loaded and what was wrong with anything
that did not.

## How the interface looks

```toml
# ~/.tau/config.toml
[tui]
theme = "dark"               # ansi (default), dark, light, high-contrast, or your own
sidebar_position = "left"    # or "right", or "off"
show_thinking = true
turn_notification = "bell"   # or "desktop": a cue after runs longer than ten seconds

[tui.keybindings]
toggle_thinking = "f2"
follow_up = "ctrl+g"
```

A theme is a TOML file whose name is the theme's name — `~/.tau/themes/ocean.toml` is `ocean` — that
names a built-in to start from and the colors it changes:

```toml
base = "dark"

[colors]
accent = "#00aaff"
muted = "gray"
```

A color is `#rrggbb` or one of the terminal's sixteen names plus `default`. A theme file Tau cannot use is
skipped and the interface says what is wrong with it rather than falling back silently. The `ansi` theme
is the default because it follows your terminal's own palette, light or dark.

Any interface action can be rebound — the twenty-odd actions in the
[keys reference](https://github.com/rajivsarvepalli/tau-rs/blob/main/docs/reference/keybindings.md) —
and three kinds of binding are refused with a reason rather than accepted and ignored: a key that types a
character by itself, a key another action already has, and `ctrl+j` for anything but a new line. A key is
written as modifiers and a name joined with `+`: `ctrl+shift+p`, `alt+enter`, `pageup`, `f3`.

`/hotkeys` shows the keys in effect; `/theme` switches and remembers; `/sidebar` toggles the panel.

## Where settings live

| File | What it is |
|---|---|
| `~/.tau/config.toml` | Yours. Tau reads it and never rewrites it. |
| `~/.tau/state.json` | What Tau remembers: the last provider and model, the theme you chose. |
| `<project>/.tau/config.toml` | Read for one table only, `[extensions]`, and only once the project is trusted. Any other setting in it is reported as not read, because a file that looked like it set `default_model` and did nothing is worse than one that says it cannot. |
| `~/.tau/credentials.json` | Logins and saved keys, readable by you only. |

The full list of settings and provider keys is in the
[configuration reference](https://github.com/rajivsarvepalli/tau-rs/blob/main/docs/reference/configuration.md);
the guide pages are
[project instructions](https://github.com/rajivsarvepalli/tau-rs/blob/main/docs/guides/project-instructions.md),
[skills and prompts](https://github.com/rajivsarvepalli/tau-rs/blob/main/docs/guides/skills-and-prompts.md),
[project trust](https://github.com/rajivsarvepalli/tau-rs/blob/main/docs/guides/project-trust.md) and
[themes](https://github.com/rajivsarvepalli/tau-rs/blob/main/docs/guides/themes.md).
