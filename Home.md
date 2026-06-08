<div align="center">

<img src="assets/blumi-logo.svg" alt="blumi" width="460">

### A local-first, provider-agnostic agentic coding companion
**One Rust core · three faces — a terminal UI, a web UI, and a phone app.**

<br>

<img src="https://img.shields.io/badge/version-0.3.0-FF4F87?style=for-the-badge" alt="version 0.3.0">
<img src="https://img.shields.io/badge/license-Apache--2.0-6B50FF?style=for-the-badge" alt="Apache-2.0">
<img src="https://img.shields.io/badge/local--first-%E2%9C%93-68FFD6?style=for-the-badge&labelColor=222" alt="local-first">
<img src="https://img.shields.io/badge/BYOK-any%20provider-9B86FF?style=for-the-badge" alt="bring your own key">

<br>

<img src="https://img.shields.io/badge/Rust-CE412B?style=flat-square&logo=rust&logoColor=white" alt="Rust">
<img src="https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white" alt="Flutter">
<img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite">
<img src="https://img.shields.io/badge/macOS-000?style=flat-square&logo=apple&logoColor=white" alt="macOS">
<img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux">
<img src="https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android">

<br>

🌸&nbsp; **rose → lavender → violet → cyan** — the Living Rose palette that runs through every surface &nbsp;🩵

</div>

---

Welcome to the **blumi** wiki — everything you need to install, configure, and run blumi across your
terminal, browser, phone, and a whole fleet of machines. blumi is a single Rust binary whose
UI-agnostic core emits one typed event stream, so every surface shows the **same live session**.

> ⭐ **Enjoying blumi?** [Star it on GitHub](https://github.com/ankurCES/blumi-cli) — it genuinely helps others find the project.

## 🚀 Get started in ~60 seconds

```sh
# 1. Install (builds the single binary; also sets up the Node + uv helpers)
curl -fsSL https://raw.githubusercontent.com/ankurCES/blumi-cli/main/install.sh | sh

# 2. Pick a provider + paste a key (or point at a local model)
blumi login

# 3. Go — the terminal UI
blumi                 # or:  blumi web   (browser UI)   ·   blumi run "…"  (one-shot)
```

New here? **[Installation](Installation) → [Configuration](Configuration) → [CLI Usage](CLI-Usage)** is the happy path.

## 🧭 Find your way

| | Guide | What's inside |
|---|---|---|
| 📦 | **[Installation](Installation)** | One-line install, prerequisites, building from source |
| ⚙️ | **[Configuration](Configuration)** | The complete `settings.json` reference — every section, field & default |
| ⌨️ | **[CLI Usage](CLI-Usage)** | Commands, the TUI, slash-commands, the autonomous loop |
| 🌐 | **[Gateway](Gateway)** | `blumi serve` + the messaging-bot gateway as always-on services |
| 📱 | **[Mobile App](Mobile-App)** | Connect the **blugo** phone app over your Wi-Fi |
| 🕸️ | **[Grid (distributed)](Grid)** · [Demo](Grid-Demo) | Run many machines as one fleet that hands off tasks |
| 🧠 | **[Memory & Knowledge](Memory-and-Knowledge)** | Semantic memory (RAG) + a code knowledge base |
| 🎙️ | **[Voice](Voice)** | Speak to / hear blumi (STT + TTS) |
| ✨ | **[Self-Management](Self-Management)** | Self-edited config/skills, routing, hooks, notifications, self-healing |
| ⚖️ | **[RPL-Judgement](RPL-Judgement)** | Adversarial, regret-minimizing pre-execution review (Raskolnikov's Loop) |
| 🛠️ | **[Development](Development)** | Architecture + hacking on blumi |
| 🩹 | **[Troubleshooting](Troubleshooting)** | When something's off |
| ❓ | **[FAQ](FAQ)** | Why blumi & how it works — for decision-makers and developers |

## 💡 What blumi can do

- **🖥️ Three faces, one session** — a crush-inspired **terminal UI**, an embedded React **web UI**, and **blugo**, a Flutter **phone app** that mirrors the TUI (and folds gracefully on foldables).
- **🔌 Bring your own model** — Anthropic, OpenAI (and any OpenAI-compatible endpoint), Gemini, Azure Foundry, or a fully **local** server. Switch per-invocation.
- **💸 Cost-aware routing** — auto-route simple turns to a cheap model and hard ones to the flagship; watch the `$ saved`.
- **🧠 Memory & code knowledge** — semantic long-term memory with RAG recall + a local code index, fully offline via a bundled embedder.
- **🕸️ The grid** — several machines sharing one secret form a fleet; your phone drives work that runs across all of them.
- **🤖 Always-on & autonomous** — an always-on gateway, an autonomous task loop, proactive discovery, and completion notifications (desktop / bot / phone / browser).
- **✨ Self-managing** — it can author its own skills, edit its own (validated) config, reload in place, and **self-heal** failed steps into learned fixes.

## 🧩 The three common setups

1. **Local (one machine).** Install, `blumi login`, run `blumi` (TUI) or `blumi web`. Nothing else
   needed. → [Installation](Installation) · [CLI Usage](CLI-Usage)
2. **Gateway + phone.** Run `blumi serve` as an always-on service; connect **blugo** over Wi-Fi (it
   auto-discovers the gateway on your network). → [Gateway](Gateway) · [Mobile App](Mobile-App)
3. **Grid (many machines).** Install on several machines, give them the same `grid.secret`; they
   auto-discover and hand off tasks. Any node — or your phone — drives the fleet. → [Grid](Grid)

## 📎 Conventions used here

- Config lives in **`~/.blumi/settings.json`** (global) + a per-project **`.blumi/`** overlay.
- Services are **`com.blumi.serve`** / **`com.blumi.gateway`** (launchd, macOS) or
  **`blumi-serve`** / **`blumi-gateway`** (systemd user, Linux).
- Secrets — API keys, the grid secret, the gateway password hash — stay in `settings.json`
  (mode `0600`), **never** in git.

<div align="center">
<br>

**[Install](Installation)** · **[Configure](Configuration)** · **[CLI](CLI-Usage)** · **[Gateway](Gateway)** · **[Mobile](Mobile-App)** · **[Grid](Grid)** · **[Memory](Memory-and-Knowledge)** · **[Voice](Voice)** · **[Self-Management](Self-Management)** · **[FAQ](FAQ)**

<sub>Made with 🌸 — Apache-2.0 · <a href="https://github.com/ankurCES/blumi-cli">github.com/ankurCES/blumi-cli</a></sub>

</div>
