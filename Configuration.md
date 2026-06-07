# Configuration

blumi reads layered configuration (via [figment](https://docs.rs/figment)):

1. Built-in defaults
2. **`~/.blumi/settings.json`** (global)
3. **`./.blumi/`** in the current project (per-project overrides)
4. Environment variables, prefixed `BLUMI_` with `__` as the nesting separator
   (e.g. `BLUMI_GRID__SECRET`, `BLUMI_LLM__MODEL`)

Secrets live in `settings.json`, which is written with mode `0600`. **Never commit it** — the
repo's `.blumi/` is gitignored.

## Fastest path: the login wizard

```sh
blumi login
```

Pick a provider, paste a key (or endpoint), and choose a model. It writes the right bits into
`settings.json`. You can re-run it any time to switch providers.

## Providers & keys

blumi is provider-agnostic. Supported providers include:

| Provider | Notes |
|---|---|
| `openai` | OpenAI **and** any OpenAI-compatible endpoint (set `base_url`) |
| `anthropic` | Claude — **API-key auth only** |
| `gemini` | Google Gemini (native client) |
| `azure` | Azure AI Foundry (Anthropic models) |
| `local` | a local OpenAI-compatible server (e.g. llama.cpp / Ollama-compatible) |
| `mock` | deterministic, for tests/demos |

Override per-invocation without editing config:

```sh
blumi --provider anthropic --model claude-sonnet-4 run "…"
blumi --provider openai tui
```

A minimal `settings.json`:

```json
{
  "llm": { "provider": "anthropic", "model": "claude-sonnet-4" },
  "providers": {
    "anthropic": { "api_key": "sk-ant-…" },
    "openai":    { "api_key": "sk-…", "base_url": "https://api.openai.com/v1" }
  }
}
```

## Other sections

`settings.json` also holds (all optional, sensible defaults):

- **`permissions`** — which tools auto-allow / ask / deny. Interactive by default; toggle
  **YOLO** (auto-approve everything) with `ctrl+y` / `/yolo` / `--yolo`.
- **`persona`** + **`personas`** — the active agent persona and your custom ones
  (e.g. `architect`, `pair`, `reviewer`). Switch with `--persona <name>` or `/persona`.
- **`executor`** — `local` (host) or `docker` (sandbox); `ssh` for a remote host.
- **`web`** — gateway password hash (set via `blumi serve pair`).
- **`voice`** — see [Voice](Voice).
- **`grid`** — see [Grid](Grid).
- **`brain`** — local-LLM approval reviewer (`off` / `advisory` / `auto`).
- **`router`** — cost-aware model routing: `mode` (`off`/`heuristic`/`hybrid`/`judge`), `light`/`heavy`
  tier provider+model, `subagent_tier`, `prefer_grid_light`. Off by default. See
  [Self-Management → Cost-aware routing](Self-Management#cost-aware-routing).
- **`always_on`** — proactive discovery: `enabled`, `autonomy` (`off`/`propose`/`auto`),
  `cadence_secs`, rate-limit + caps. Off by default. See
  [Self-Management → Always-on discovery](Self-Management#always-on-discovery).
- **`hooks`** — lifecycle hooks: `user_prompt_submit` shell commands inject their stdout
  as turn context; `pre_tool_use` commands can **block** a tool call by exiting non-zero
  (with a `matcher` to scope by tool). Off by default. See
  [Self-Management → Lifecycle hooks](Self-Management#lifecycle-hooks).
- **`notify`** — completion notifications when an autonomous run (`blumi loop` /
  always-on discovery) finishes: `desktop` (OS notification), `bot`
  (`{transport,target}` to a Telegram/Discord/Slack/WhatsApp gateway), and `web_push`
  (browser Web Push, secure-context only), gated by `on`. Off by default. See
  [Self-Management → Completion notifications](Self-Management#completion-notifications).
- **`acceleration`** — GPU/accelerator mode for the bundled embedder (`auto` / `cpu` / `apple` /
  `cuda`). See [Memory & Knowledge → GPU acceleration](Memory-and-Knowledge#gpu-acceleration).
- **`heal`** — self-healing & evolution (reflex recovery budget, failure→fix learning, autonomy).
  See [Self-Management → Self-healing](Self-Management#self-healing--evolution).
- **`embeddings`** / **`memory`** / **`knowledge`** — local embeddings, semantic memory, and the
  code knowledge base. See [Memory & Knowledge](Memory-and-Knowledge).
- **`mcp_servers`**, **`lsp_servers`**, **`gateway`** (messaging bots), **`git`** (commit identity).
  - Under **`gateway.telegram`**: `token` (from @BotFather), `allowed_chats` (empty = serve
    anyone), and **`voice`** — transcribe inbound voice notes + speak replies, **off by default**
    (opt in with `"voice": true`; also needs `voice.*` configured).

## Auto-continue (token budget)

When a turn stops only because it hit the per-turn tool cap, blumi auto-continues the same
session and narrates each step. It's bounded by **both** a step budget
(`llm.max_auto_continue`, default 12) **and** a token ceiling (`llm.max_auto_continue_tokens`,
default 400k) — whichever is hit first. Tune live in the TUI with `/autocontinue <n>` (0 disables).

## Memory

Two markdown files the agent reads/writes: project **`MEMORY.md`** and your **`USER.md`** (in
`~/.blumi/`). View/edit them in the TUI (`/memory`), the web/phone control center, or on disk.
