Organised by the sentence you saw. If you have nothing to go on, run `tau doctor`: it prints the version,
the home it is using, whether `config.toml` parsed and what was wrong with it, which providers are ready,
how many sessions exist, whether this project needs trust, and which extensions are in the binary. It
never sends a network request, so its silence about connectivity is not evidence about connectivity.

The long-form page in the repository is
[when it does not work](https://github.com/rajivsarvepalli/tau-rs/blob/main/docs/guides/troubleshooting.md);
this is the lookup table.

## "No credentials for …"

```text
No credentials for Anthropic. Run `tau login anthropic` (/login anthropic inside Tau) or set ANTHROPIC_API_KEY.
```

Nothing is saved for the provider that was chosen. `tau providers` shows each provider's variable and
whether it is ready. A saved key or login is used **before** an environment variable, so exporting a
second key does not override a saved one — `tau logout <provider>` clears the saved one.

## "Model … is not configured for provider …"

A mistyped model is answered with the name it resembles, and the message ends with the command that lists
what is there. `-m provider/model` reaches a model on another provider. If the name is right and the list
is short, you are offline: `--offline`, `TAU_OFFLINE` and `offline = true` all stop discovery, leaving the
shipped and cached lists as the whole of what you can pick. `tau update --models` refreshes them.

## "tunnel error", "Connection refused", or a failure that names no proxy

That is a proxy. A proxy variable pointing at a port where nothing listens produces exactly this, because
the HTTP client could not reach the proxy — the word *proxy* does not appear. Unset `HTTPS_PROXY`,
`HTTP_PROXY`, `ALL_PROXY` or start it. Keep `localhost` and `127.0.0.1` in `NO_PROXY` if you also run a
local server, or your own endpoint is reached through the proxy and fails there.

## A login that sits there

The login printed a URL and is waiting on a local port: 1455 for OpenAI Codex, 53692 for Anthropic. If no
browser opened, that is fine — open the URL anywhere and **paste back** the redirect, a query string, a
`code#state` pair or the bare code. The `state` is checked, so a paste from an earlier attempt is refused
rather than spent. On WSL2, in a container, or over SSH the redirect cannot reach `localhost` here: bind
somewhere reachable with `TAU_OAUTH_CALLBACK_HOST=0.0.0.0 tau login anthropic`, or just paste.

GitHub Copilot takes a device code instead: it shows a code and a page, polls at GitHub's interval, backs
off on `slow_down`, and gives up when the code expires, saying which happened.

## "Bedrock profile cannot be resolved"

Tau reads environment keys, static keys in the shared credentials files, and a profile's
`credential_process`. It does not do SSO, role assumption or instance metadata, and the error tells you to
export credentials or use a `credential_process`. That is a decision, recorded in the
[differences from the Python version](https://github.com/rajivsarvepalli/tau-rs/blob/main/docs/upstream.md).

## "Tau is still working. Press Escape to interrupt before compacting."

Not an error: `/compact` will not run while a run is in flight, because the conversation is still changing
underneath it. Esc, then `/compact`.

## "There is not enough context to compact while keeping the recent messages."

The window is too small for a summary and the kept tail together. Shorten the recent turn, or switch to a
model with a bigger window. `--no-auto-compact` stops Tau summarizing on its own at all, and then a run
that fills up stops rather than quietly losing detail — `/compact` still works when you decide what to
keep.

## A session that is not saving, or will not open

- **Not saving**: a full disk, a lost mount, or a file moved away. Tau tells you once and keeps working,
  writes what it owes with the next entry that can be written, and tries again at close. If the file was
  archived by another terminal, `tau unarchive` it *while the session is still open*.
- **In no list, though the file is there**: a listing answers "which files here read as sessions", and a
  file that reads as nothing is in no picker and no command's reach. `tau doctor` reads the files instead
  of counting them and names up to three of the worst.
- **`tau rename` / `archive` / `unarchive` / `delete` refuses it**: that session was written by the Python
  version, which finds its sessions by the path in its own index. Use the Python version for those.
- **Two Tau processes on one file**: they take turns. The lock files are empty, stay put, and can be
  deleted while no Tau is running.

## A key does not do what the documentation says

| Symptom | What is going on |
|---|---|
| Shift+Enter sends instead of a new line | Shift+Enter needs a terminal supporting the kitty keyboard protocol. **Ctrl+J always makes a new line.** |
| Ctrl+C quit when you meant to interrupt | It clears the prompt, then interrupts, then quits on the second press within two seconds — only if no other key or paste came between. |
| Cannot select transcript text | Tau takes the mouse for the wheel. Hold your terminal's modifier while dragging. |
| `/copy` did nothing you can see | It needs OSC 52 clipboard access. Tau reports *which* answer it copied, not whether the terminal accepted it — paste somewhere to check. |
| `/sidebar` will not show | The terminal is under 96 columns. |
| A question will not take keys | Intentional, for a moment: what you were typing cannot answer it. |
| Colours gone | Print mode writes colours only when stderr is a terminal and `--output` is not in play. `NO_COLOR` also turns them off. The interface's colours come from the theme. |

## "My AGENTS.md is ignored"

`/trust` inside a session, or `tau trust` outside, says what is decided. The question opens on **Not now**
and saves nothing, so it asks again; *Do not trust this folder* is a saved decision. Outside the interface
the answer is no. Also check `--no-context-files` and `--no-skills`, whether you are inside the project
root that Tau identifies (the nearest directory above you holding `.git`), and `/resources`, which names
what was wrong with any file that did not load. A project's `.tau/config.toml` is read for `[extensions]`
and nothing else, and anything else in it is reported as not read.

## "I ran `tau install` and nothing changed"

It did change, quietly: an installed extension builds a new binary at `~/.tau/bin/tau`, and the stock
binary hands over to it when one exists. `tau extensions` shows what is in *this* binary and what is
installed. `TAU_NO_HANDOVER=1` keeps the stock one in charge, which is what you want when the installed
binary is the thing that is broken. `off` in `[extensions]` removes an extension from a run; it does not
uninstall it.

An extension that fails is an error row in the conversation, not text across the screen; the first three
are shown and the rest are printed when you leave. A hook that hangs does not hold everything:
`agent_settled` has three seconds. Find the culprit with `--no-extensions`, then one at a time with
`--without-extension`.

## A script got an unexpected status

1 means a request or command failed and the reason is on stderr; 2 means the command line was not
understood; 124 means `--timeout` ran out with the partial run saved; 129/130/143 are terminal gone,
interrupt, asked to end; 141 is a pipe that stopped reading, which ends a listing but never a print-mode
run. `--output` refuses to overwrite a file it did not write, and says so with the fix in the sentence:
say `--force`.

## Reporting it

`tau -v` and `tau doctor` whole; the exact command and what you expected; the last lines of
`~/.tau/logs/provider-errors.jsonl` if a request failed — it holds the error and never the conversation,
which is what makes it safe to paste; whether it reproduces with `--no-extensions`; and a session export
rather than a raw file, read first, because an export can carry text a summary quoted from hidden context.

If it needs no model to reproduce, say so: `TAU_FAKE_PROVIDER` runs the real binary against a script.
