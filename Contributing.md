The bar for a change is: it builds, it lints, every test passes on three platforms, and the documentation
says what the code now does. There is no separate contribution guide in the repository — this page is the
nearest thing to one, and the authoritative statements are in
[design principles](https://github.com/rajivsarvepalli/tau-rs/blob/main/docs/internals/design-principles.md)
and [testing](https://github.com/rajivsarvepalli/tau-rs/blob/main/docs/internals/testing.md).

## The gates

```bash
cargo fmt --all --check
cargo clippy --workspace --all-targets --locked -- -D warnings
cargo test --workspace --locked --all-targets
```

All three run on every push and every pull request, on Linux, macOS and Windows. Run them before you push,
not after CI does; the tests are quick and the queue is not. Two notes from experience:

- **Run the workspace whole.** Several process and spawn tests — the background and extension ones in
  particular — pass alone and fail under load, and the runners are where those races surface first.
- **`clippy -D warnings` catches what `cargo test` does not.** An unneeded `mut` in a test file is a green
  local run and a red CI run.

The lints themselves are set in the workspace manifest: `unsafe_code` forbidden, `missing_debug_implementations`
warned, `unwrap_used`, `dbg_macro` and `todo` warned, clippy `all` at warn. The code is written wide — one
thought on a line where it fits — and `rustfmt.toml` says so, so `cargo fmt` keeps that style rather than
rewrapping it.

## Nothing in the tests touches a model

Providers are tested against local mock servers, and everything above them runs on a scripted provider:

| Tool | What it gives you |
|---|---|
| `FakeProvider` | Turns scripted answers into a real event stream, in code or from a JSON array. |
| `ScriptedSession` (the `testing` feature of `tau-coding`) | A whole real session — tools run, events emit, the file is written — whose model is a script. |
| `TAU_FAKE_PROVIDER=<path>` | The real `tau` binary, driven by a JSON script. |

The CI test jobs point every proxy variable at a port where nothing listens and then ask the HTTP client
this repository actually uses whether it can still reach out, so "no test uses the network" is proved rather
than trusted. Loopback stays direct, because the suites' own mock servers listen there.

One live run against a real model has been made, and it is recorded with its commit, its binary hash and its
token counts in the
[build journal](https://github.com/rajivsarvepalli/tau-rs/blob/main/dev-notes/README.md#against-real-services).
New work is not: there is one authorized run, and it has been spent.

## Documentation is part of the change

"Documentation follows implementation" is one of the project's rules, and it is enforced by tests rather
than by intent. `crates/tau-coding/tests/docs.rs`, `crates/tau-cli/tests/docs.rs` and
`crates/tau-tui/tests/docs.rs` check that:

- every slash command, and every alias, is in the slash-command reference — and that the reference lists no
  command that does not exist;
- every configuration setting and every provider and model key is in the configuration reference, and every
  TOML example in the docs parses cleanly against the real catalog;
- every event kind and every streaming step is in the events reference;
- every CLI option and subcommand flag is in the command line reference, and no option is named there that
  does not exist;
- every rebindable key action is in the keys reference with its real default, every theme color name is in
  the themes guide, and the example theme parses;
- every entry kind, lock file and path in the Tau home is in the files reference with the fields such an
  entry actually carries;
- every environment variable the program reads is named by a document;
- every link resolves, every `#anchor` matches a heading that exists, and the README links every page under
  `docs/`;
- the code the guides show is the code that compiles: the extension guide quotes `hello-tool` line for line,
  the frontend guide quotes the compiled `repl.rs` example, and the README's harness snippet is the crate's
  own documented example;
- the Markdown itself is sound — no heading glued to the paragraph above it, no link written inside a code
  span, no three blank lines where a section used to be;
- the count of example extensions in `extensions/` agrees across the three documents that state it, and every
  example exports the entry point `tau install` needs.

So: add a flag and `docs/reference/cli.md` must change in the same PR, or a test fails. Add a docs page and
the README must link it. Add an extension and three documents must count it correctly and name it. This is
not bureaucracy — every one of those checks exists because the drift happened and no tool noticed.

## House rules for the work itself

**One change per pull request, titled as a sentence about what is now true.** The history reads like
"A fork copies the conversation, not the obligation", "A command that takes nothing says so", "The delete
line counted its messages twice". Write the title as the claim the change makes good on, and put the
evidence in the body.

**Every change adds a numbered entry to `dev-notes/README.md`, appended at the end.** What was wrong, what
it is now, how it was verified, and a `Try it:` line a reader can run. These are the build journal, and they
are read: several checks in this repository exist because a journal entry described a bug class worth
guarding. Expect the entries to conflict when several pull requests are open, and keep both sides' text in
numeric order when resolving.

**Verify a check by breaking the thing it checks.** When you add an assertion or a test, remove the code it
covers, watch it fail for the reason you expect, then put the code back. Several tests in this project's
history passed with the fix removed — which means they were not testing the fix.

**Never ask the clock a question the program can answer.** Anything ordering or comparing by mtime needs the
times set explicitly (`File::set_modified`), not taken on faith from a filesystem whose granularity varies by
platform. Two bugs of this shape have been found in CI on runners that were slower or coarser than the
laptop that wrote the test.

**Fail closed when a number cannot be read.** A prune that cannot parse a count deletes nothing; a name that
fits two sessions is refused with both ids; a command handed an argument it cannot use says so. The pattern
throughout is that the ambiguous case must cost a re-run, not data.

**A merge-conflict marker is valid prose.** In Markdown a line of `=======` under text is a heading underline,
and in a comment it is a comment: it compiles, it passes every test, and it reads like a mistake. There is a
pre-push hook for it (`.githooks/`) and a test that runs `git grep` over the tree. Use `git add` on paths,
not `-A`, when a rebase might be unfinished.

## Merging

`main` is protected by the four checks — format and lints, and tests on the three platforms — and
auto-merge is not enabled, so a merge is a deliberate act once a branch is green. Branches need not be
up to date to merge, but a branch that is not will conflict at the end of the journal, so bring `main` in
before asking for the merge.
