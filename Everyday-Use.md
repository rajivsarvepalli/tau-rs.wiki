Most of the difference between using an agent and watching one is what you can do while it is
working. This page is the part of the interface people learn second.

## Talking to a run that is already going

| Do | Key | What the agent does with it |
|---|---|---|
| Steer | **Enter** while Tau works | Reads your message after its current step, then continues. The run is the same run. |
| Queue a follow-up | **Alt+Enter** | Runs when the agent would otherwise stop. |
| Hand it in for later | `/later <prompt>` | Written to the session file, and run when the session is quiet — after the run in flight settles, oldest first, one prompt per settle. It survives closing Tau: reopen and the session says how many wait. |
| Interrupt | **Esc** | Stops the run. Tool calls that were in flight get results saying they were interrupted, so the conversation stays valid to the provider. |

Queued and steering messages belong to the run that is going; `/later` outlives it. An interrupt is a
stop, not a pause: what is still queued keeps waiting rather than being half-spent.

Interrupting gives queued messages back to you instead of dropping them. If you have typed something
by the time one arrives, it is put in front of your text. **Up** on an empty prompt takes back the last
queued message so you can change it or drop it.

## Getting back what scrolled past

`/find <words>` searches the whole conversation and jumps to the thing that said it. Every word has to
turn up in one thing said — one message, one answer, one tool's output — which is the same rule
`tau sessions --query` uses across sessions, so the two do not mean different things by the same shape
of question.

It searches the conversation rather than the screen: thinking is searched, and the whole of a tool's
output even when the transcript is showing six lines of it. Each row says what kind of thing said it,
because finding `panic` inside a test's failure output is a different answer from finding it in an
answer. Choosing a row puts that thing at the top of the view and changes nothing else — the record of
what happened is not re-folded or re-sorted.

Scrolling: **PageUp / PageDown**, the mouse wheel, **Ctrl+Home / Ctrl+End**. While you are scrolled up,
new output does not move what you are reading.

## Reading an answer without drowning in it

- Thinking is hidden behind a one-line marker; **Ctrl+T** shows it.
- Tool output is cut to six lines; **Ctrl+O** shows it in full and opens summaries.
- The calls of one answer are grouped under one headline — `┌ 3 tool calls · read ×2, bash` — because an
  answer that asked for three files did one thing three times.
- `/copy` puts an answer on the clipboard; `/copy 2` takes the one before the last, and the reply says
  which went, since the clipboard cannot show it. It needs a terminal that lets programs set the
  clipboard (OSC 52); where that is disabled, Tau tells you which answer it *tried* to copy, so paste
  somewhere to check.
- Selecting transcript text is your terminal's job: hold its modifier (Shift, or Option) while
  dragging, since Tau takes the mouse for the wheel.

## Files and images in the prompt

- **`@`** completes files and directories of the project, following `.gitignore`, from an index built in
  the background so typing never waits for it. It works outside the project too — `@../sibling/`,
  `@~/notes/`, an absolute `@/etc/hosts` each list the directory they name, answered by reading that one
  directory rather than indexing the world.
- **An image path in your prompt attaches the image** (png, jpg, gif, webp, up to 5 MB) when the model
  accepts images. A file dragged into the terminal arrives as a paste of its path, in quotes if it has a
  space in it, however your terminal wrote it.
- **`!git status`** runs a shell command and adds the command and its output to the conversation, so the
  model sees them next turn. **`!!git status`** runs it and keeps it out of the model's context — still
  saved in the session, still shown to you. The prompt marker changes from `›` to `$` as soon as the line
  starts with `!`, so you can see that Enter will run something.
- Paste works, including several lines. A paste over 2,000 characters shows as a short label and sends
  in full; deleting the label drops that paste.

## When Tau asks you something

It asks before loading a project's own instructions, and an extension can ask a question of its own. A
question appears over the conversation, and:

- a question with choices also takes an answer typed in place of one of them; typing filters the list
  and the last row is what you wrote;
- it takes no keys until the keyboard has been still for a moment, showing `one moment…`, so what you
  were typing when it appeared never answers it;
- **Esc** closes it without an answer, and whoever asked is told nobody answered;
- questions wait their turn — the next appears when the one on screen is answered.

## The state of things

`/session` (also `/status`) shows the model, the context, token and cost totals and the session's file.
The status line under the prompt carries the model, the thinking level, how full the context is and what
the session has cost, with the session's name, working directory and Git branch at its right end.
`/sidebar` adds a panel with the same plus queued messages and status lines from extensions; it needs a
terminal at least 96 columns wide.

The tab title says `tau · <name>` while it waits and carries a moving mark while a run is out with the
session. That is the one thing visible from another tab, which is why the mark comes first and why a
question on screen leaves the title still — a question asks to be answered.

## Next

- [Sessions and history](Sessions-and-History) for going back and branching.
- [Customising Tau](Customising-Tau) for keys, themes and the sidebar.
- The reference: [keys](https://github.com/rajivsarvepalli/tau-rs/blob/main/docs/reference/keybindings.md),
  [slash commands](https://github.com/rajivsarvepalli/tau-rs/blob/main/docs/reference/slash-commands.md),
  [the interface guide](https://github.com/rajivsarvepalli/tau-rs/blob/main/docs/guides/tui.md).
