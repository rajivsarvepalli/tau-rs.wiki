Every session is one append-only JSONL file under `~/.tau/sessions/`, in a folder named for the
project. Nothing in it is ever rewritten, which is what makes the rest of this page possible.

The file is a tree, not a line: each entry names its parent. Compaction, renaming, bookmarking and
going back are all just entries, so the record of what happened stays intact even when what the model
sees changes.

## Coming back to work

```bash
tau -c                   # continue the last session of this directory
tau -r 4f2a              # resume by id, a unique id prefix, a name, or a path to the file
tau sessions             # this directory's sessions
tau sessions --all       # every project
tau sessions --query "rate limiter"    # by what was said in them
tau sessions --archived  # the hidden ones
tau rename 4f2a "auth rework"          # name it from outside
```

A session is named from its first message unless `session_naming = false`. You can rename it with
`/name` inside Tau or `tau rename` outside, and open it by that name afterwards. `--query` reads the
session files, so it is slower than listing them, and it matches sessions where every word appears in
one thing said — a message, a bookmark, the name. A name that fits two sessions of the directory is
answered by naming both ids rather than by asking the clock which is newer.

If you do not want a session kept: `tau --no-session`. `--session-id <id>` chooses the id, for a script
that needs to know it; the id must be free, and Tau refuses one that any project already has, archived
or not.

## Going back

Three operations that look similar and are not.

| Command | What it does | What it leaves behind |
|---|---|---|
| `/tree` | Go back to an earlier point and continue from there. The next message starts a new branch. | The branch you left stays in the file, visible in `/tree`. |
| `/retry [what to do differently]` | Ask the last thing you said again, from just before it. Text you add is appended to the original as its own paragraph, so `/retry focus on the locks` re-asks the same question with that said. | The answer you rejected stays in the tree; `/tree` shows it. |
| `/fork` | Copy this conversation into a new session and continue there. | The original is untouched. Prompts queued with `/later` stay in the session that asked for them — a fork copies the conversation, not the obligation, and it says how many are waiting there and runs none of them. |

`/label [text]` bookmarks the current point; `/label` with no text removes it. Labels show up in exports
and are one of the things `tau sessions --query` searches.

## What it cost

```bash
tau usage                        # this directory's sessions, by model
tau usage --all --by day         # every project, one row per local day
tau usage --by project --json    # per project, machine-readable
tau usage --days 7
```

The rule that shapes the numbers: **a response is counted once, however many files carry it.** `/fork`
copies entries with their ids and `/retry` leaves a branch whose messages are also in the file it came
from, so adding each file's figures would bill shared history once per copy. What a subagent spent is
included, which matters because a subagent's work lands in a file you may never open.

The figures are what the session files say the provider reported, priced with the catalog the running
`tau` has. A model with no price anywhere makes its row's cost unknown rather than zero, so a total is
never quietly too low. Inside a session, `/session` shows the same totals as they stand.

## Exporting, hiding and removing

```bash
tau export 4f2a session.html     # format guessed from the extension: .html, .md, .jsonl
tau export 4f2a --format html --include-jsonl full.html
tau archive 4f2a                 # hide it from the lists without deleting it
tau unarchive 4f2a
tau delete 4f2a
tau delete --older-than 30       # lists the group first; --yes to actually delete
```

The HTML export is standalone and offline: no scripts, no fetching. It leaves the conversation's JSONL
out unless you ask with `--include-jsonl`, which is a deliberate difference from the Python version.
Exports are shareable, and Tau says so when one needs reading first: a JSONL export holds entries the
model was shown and the interface never displayed, and an HTML export of a session with a summary or a
discarded branch in it can carry text those summaries quoted from hidden context.

`tau delete` is this version's command; the Python version only archives. It refuses a group it cannot
read the number of, it lists the sessions before removing them, and it will not remove a session written
by the Python version — that version finds its sessions by the path in its own index, so deleting one
from here is a hole in a list it keeps. `tau rename`, `archive` and `unarchive` refuse those too, for
the same reason; use the Python version for them.

## When saving goes wrong

A session file that cannot be written — full disk, lost mount, moved away by another terminal — is told
once and worked around: Tau keeps going, writes what it owes with the next entry that can be written,
and tries again when the session closes. If the file was moved, `tau unarchive` it while the session is
still open and it catches up. A file that has stopped reading as a session is named by `tau doctor`.

All of that, and the rest, is in the reference:
[sessions](https://github.com/rajivsarvepalli/tau-rs/blob/main/docs/guides/sessions.md) and
[files on disk](https://github.com/rajivsarvepalli/tau-rs/blob/main/docs/reference/files.md).
