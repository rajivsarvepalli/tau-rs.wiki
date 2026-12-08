A model can only read so much at once: its *context window*. Everything in a request counts against it —
the system prompt, the tool definitions, and the whole conversation so far. Tau tracks how full the
window is and summarizes older conversation before it overflows.

## What the meter means

```text
Context: about 46.2k of 200.0k tokens (23%), window from the catalog
  measured by the provider: 45.1k, estimated since: 1.1k
Automatic compaction: above 183.6k tokens
```

Only the `measured by the provider` figure is a provider's number, and it is exact for everything up to
that response. What came after is estimated: roughly four bytes of text per token, four tokens per
message, sixteen per tool definition, and a fixed 1,200 tokens for any image — providers scale images
down, so a thumbnail and a full-page screenshot cost the same estimate. The numbers are for comparing
two files or two turns, not for booking a cost.

The window itself comes from the provider when it reports one, otherwise from the catalog, otherwise it
is assumed to be 128k, and the line names which. If a meter looks wrong, the window source is usually
the reason rather than the arithmetic. `/session` shows all of this, and the sidebar shows the share in
use.

## What is in the prompt, and what it costs

| Command | Shows |
|---|---|
| `/system` | The assembled system prompt, part by part, with the file or setting each part came from. |
| `/context` | The project instruction files in use, broadest first, and about how much each takes. `browse` opens their contents. |
| `/resources` | Every skill and prompt template that loaded, what each costs and *when* that is paid, plus what was wrong with any that did not load. |
| `/reload` | Reads skills, templates, instruction files and extensions again, without restarting. |

A skill costs its body only when it is used; an instruction file goes with every turn, which is why a
directory's `AGENTS.md` is worth keeping short. Nothing about the prompt is hidden — `/system` is the
answer to "why does it keep doing that".

## When Tau summarizes

| Trigger | When |
|---|---|
| `/compact [instructions]` | When you ask. The instructions tell the summarizer what to pay attention to. |
| Automatically | Above the threshold: before each model request, in the middle of a long run of tool calls, and after a run ends. |
| After an overflow | When the provider rejects a request for not fitting, Tau compacts and sends it once more. |

Each one is announced in the transcript and in the event stream, with the reason.

The threshold is derived from the window: the room left free is 16,384 tokens or a fifth of the window,
whichever is smaller, and the recent conversation kept word for word is 20,000 tokens or half the
threshold, whichever is smaller. So a small local model compacts in time instead of silently losing the
start of its prompt:

| Window | Compacts above | Keeps about |
|---|---|---|
| 200,000 | 183,616 | 20,000 |
| 32,000 | 25,600 | 12,800 |
| 8,192 | 6,554 | 3,277 |

The kept part starts at the beginning of one of your messages where it can, so a turn stays whole. Inside
one very long turn it may start at an assistant message, never at a tool result, which would be left
without its call.

## What a summary is

Compaction replaces the older part of the conversation with a summary and keeps the recent part as it is.
The session file keeps everything: compaction adds one entry that says "from here on, read this summary
instead of everything before entry X", and `/tree` and exports still show the whole conversation.

The summary is written by the model you are using, in a fixed shape — goal, constraints, progress,
decisions, next steps, critical context — followed by the files the summarized part read and changed. When
a conversation is compacted a second time, the earlier summary is *updated* with what happened since, not
summarized again, so details are not lost twice over.

If the summary request itself fails, nothing changes: the conversation stays as it was, the interface says
why, and Tau does not try again in the same run. A summary request that is itself too large for the model
is retried once with half the text. After an overflow the context has to shrink whatever it takes, so if
even the recent part is larger than the threshold — one enormous tool result — only the summary is kept.

## Turning it off, or moving the threshold

```toml
# ~/.tau/config.toml
auto_compact = true              # false turns automatic compaction off
auto_compact_threshold = 120000  # compact above this many tokens instead
```

```bash
tau --no-auto-compact "…"                 # for one run, without touching your settings
tau --auto-compact-threshold 90000 "…"    # a different threshold for one run
```

With automatic compaction off, `/session` says `Automatic compaction: off`, a run that fills up **stops**
rather than quietly losing detail, and `/compact` and the recovery after an overflow still work — those
are decisions you or a failure made rather than the scheduler's. The two flags cannot be combined,
because they are two different answers about the same pressure. A script that must not lose detail uses
`--no-auto-compact`; the next person to open the session can see why it is long.

## Two messages that look like errors and are answers

- **`Tau is still working. Press Escape to interrupt before compacting.`** — `/compact` will not run while
  a run is in flight, because the conversation is still changing underneath it.
- **`There is not enough context to compact while keeping the recent messages.`** — the window is too small
  for the summary and the kept tail together. Shorten the recent turn or use a larger window.

The reference page is
[context and compaction](https://github.com/rajivsarvepalli/tau-rs/blob/main/docs/guides/context.md);
what happens when a request fails before the context is the question is in
[Troubleshooting](Troubleshooting).
