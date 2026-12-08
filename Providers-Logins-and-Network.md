A *provider* is a service that serves models. Tau ships a catalog of them, and the catalog is plain
data: which protocol, which base URL, which models, what each costs, what each can do.

## What is available

`tau providers` lists them with the variable each one reads and whether it is ready right now:

```text
anthropic     -   not configured   ANTHROPIC_API_KEY        20 models   Anthropic
openai        -   not configured   OPENAI_API_KEY           54 models   OpenAI
bedrock       -   not configured   AWS_BEARER_TOKEN_BEDROCK 22 models   Amazon Bedrock
llama.cpp     -   no key required                           0 models    llama.cpp
```

There are 29 built-in providers — the Python version's 28 carried over as data, unchanged, plus Amazon
Bedrock — covering Anthropic, OpenAI, Google, Mistral, DeepSeek, Groq, Cerebras, OpenRouter, Hugging
Face, Together, Fireworks, xAI, NVIDIA, Moonshot, Kimi, MiniMax, Xiaomi, OpenCode, GitHub Copilot and
others, plus a llama.cpp integration that needs no key. You can add any OpenAI-compatible endpoint of
your own, and you can correct a built-in one.

## Four ways to give Tau credentials

| Way | How |
|---|---|
| An account | `tau login openai-codex` (a ChatGPT subscription), `tau login anthropic` (a Claude subscription), `tau login github-copilot`. Short names work: `codex`, `chatgpt`, `claude`, `copilot`. Anthropic has two logins, `anthropic-subscription` and `anthropic-api`. |
| A saved API key | `tau login <provider>` and paste the key. It goes to `~/.tau/credentials.json`, readable by you only. |
| An environment key | Set the provider's variable — `tau providers` shows it. `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `GEMINI_API_KEY` and so on. |
| AWS credentials | For Bedrock: environment keys, static keys in `~/.aws/credentials` (or `AWS_SHARED_CREDENTIALS_FILE`), or a profile's `credential_process`. |

Plus one for a server you run yourself:

```bash
tau login local --url http://localhost:11434/v1 --model qwen3-coder
tau login                              # or choose "add": URL, model ids, optional key
```

**Order matters.** A login or key saved in `~/.tau/credentials.json` is used *before* an environment
variable, so exporting a second key does not override a saved one. `tau logout <provider>` removes what
was saved, and `tau providers` then reports what is missing.

## When there is no browser here

Account logins open a browser and wait for the provider to send a code back. The address is fixed by the
provider, so the port Tau listens on is too:

| Login | Tau waits on |
|---|---|
| OpenAI Codex | `http://localhost:1455/auth/callback` |
| Anthropic | `http://localhost:53692/callback` |
| GitHub Copilot | no port — a device code instead |

Tau prints the URL before it opens anything, and opening the browser is best effort: `open` on macOS,
`cmd /C start` on Windows, `xdg-open` elsewhere, and silence if none of them is there. So a machine with
no browser finishes a login the way a machine with one does — **paste back what the browser was
redirected to**. Tau accepts the whole redirect URL, a bare query string, a code with the `state` after
a `#`, or the code alone. The `state` Tau issued is checked against whatever comes back, so a paste left
over from an earlier attempt is refused rather than spent.

`localhost` is the part that is wrong when Tau and the browser are on different machines: WSL2, a
container, an SSH session on a server. Two ways through:

- **Paste the redirect.** Nothing needs to bind. This is the way that always works.
- **Bind somewhere the browser can reach:** `TAU_OAUTH_CALLBACK_HOST=0.0.0.0 tau login anthropic`, with
  the port forwarded or the machine reachable. When the bind fails Tau does not try another interface; it
  waits for a paste, and the login still finishes.

GitHub Copilot never needs a redirect. It asks first whether the account is on a GitHub Enterprise
Server domain — blank means `github.com`, and what you answer is stored with the login because the
address of the models is derived from it — then shows a code and the page to type it into, and polls at
the interval GitHub asks for, backing off on `slow_down`, and stops when the code expires, saying which
of those happened. Esc gives up.

### After a login works

A stored login carries the time it stops working, pulled back by five minutes so Tau renews it before the
provider starts refusing it, and the last minute of that counts as expired too. Several Tau processes
sharing one login take turns renewing it under a lock beside the credentials file, because providers
rotate refresh tokens on use and two simultaneous renewals would burn one. An access token and a refresh
token are redacted in every debug print. If a login stops working anyway: `tau logout <provider>` then
`tau login <provider>`.

## Through a proxy

Every request outside the model answers — the model requests themselves, a catalog refresh,
`tau models --probe`, a login — goes through a client that reads `HTTP_PROXY`, `HTTPS_PROXY`,
`ALL_PROXY` (each also in lowercase) and `NO_PROXY`, and on macOS and Windows the system's own proxy
settings where the environment says nothing. `socks://` is taken as `socks5://`; `socks5h://` lets the
proxy resolve the hostname. There is no proxy key in `config.toml`: those are the two places Tau looks.

Two failures that are easy to misread:

- **A proxy that is set and not running looks like an outage.** You get
  `tunnel error: failed to create underlying connection: tcp connect error: Connection refused`, with no
  word about proxies in it, because it was the HTTP client that could not reach the proxy. `tau doctor`
  reads configuration and never sends a request, so it cannot tell you which of the two it is.
- **A local endpoint is a host like any other to a proxy.** Keep `localhost` and `127.0.0.1` in
  `NO_PROXY`, or a server on your own machine is reached through the proxy and fails there.

`--offline` has nothing to do with proxies: it stops model discovery and the public catalog refresh.
Requests still go out, and still use the proxy.

## Choosing what answers

```bash
tau -m anthropic/claude-sonnet-5      # provider/model on the command line
tau -t high "…"                       # thinking level for this run
/model                                # choose from a list; Tab filters to favorites, Space marks one
/thinking                             # show or set the level; Shift+Tab steps through them
/favorites                            # the models Ctrl+P and Alt+P step through
```

Thinking levels are `off`, `minimal`, `low`, `medium`, `high`, `xhigh` and `max`; a model that lacks the
one you asked for starts at its provider's default. Which levels exist, what the window is and what a
model costs come from the catalog, from the provider when it can report them, or from your
`config.toml` — and `/session` names which.

### The list of models

`tau models` reads the shipped catalog and the last cached refresh without touching the network. To
refresh deliberately: `tau update --models`, which pulls public facts from models.dev and NVIDIA, caches
them for four hours, and never changes which protocol a provider uses. `tau models --provider <name>`
lists one provider's models, `--all` includes providers with no credentials, and `--probe` asks an
OpenAI-compatible server what its models can do and prints what to write down. Nothing about models is
discovered at startup unless you ask; `--offline`, `TAU_OFFLINE` and `offline = true` all stop
discovery.

### Local models

An independently running llama.cpp server is a provider of its own:

```bash
tau local                 # what is loaded, and what you can pick
tau local search qwen3    # search Hugging Face for GGUF files
tau local download owner/repo:Q4_K_M
tau local load model.gguf
tau local use model       # choose it for the next request
```

Its address is `LLAMA_BASE_URL` or `llama_base_url` in `config.toml`, defaulting to loopback port 8080,
with `LLAMA_API_KEY` if you set one. Router changes — downloading, loading, unloading — ask for
confirmation unless you pass `--yes`.

## Adding a provider, or correcting one

A `[[providers]]` table in `~/.tau/config.toml` adds a provider, or changes the built-in one of the same
name — only the parts you name:

```toml
[[providers]]
name = "work-gateway"
api = "openai-responses"
base_url = "https://gateway.example.com/v1"
models = ["gpt-5", "o4-mini"]

[[providers]]
name = "anthropic"
timeout_seconds = 300
[providers.model_metadata.claude-sonnet-5]
context_window = 300000
```

Where a server imitates OpenAI or Anthropic and leaves something out, `compat` says so: streaming usage,
`reasoning_effort`, `store`, and the name of the output-limit field. The full set of keys is in the
[configuration reference](https://github.com/rajivsarvepalli/tau-rs/blob/main/docs/reference/configuration.md).

## Read next

- [Providers and models](https://github.com/rajivsarvepalli/tau-rs/blob/main/docs/guides/providers-and-models.md)
  and [local models](https://github.com/rajivsarvepalli/tau-rs/blob/main/docs/guides/local-models.md) in the repository.
- [Troubleshooting](Troubleshooting) for the messages you get when none of this works.
- [Bedrock in the reference](https://github.com/rajivsarvepalli/tau-rs/blob/main/docs/guides/providers-and-models.md#amazon-bedrock) —
  including what Tau will not resolve for you, which is SSO, role assumption and instance metadata.
