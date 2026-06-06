# blumi — Help & Setup

Welcome to the **blumi** wiki — the setup and help documentation for the CLI, the always-on
gateway, the **blugo** phone app, and the distributed grid.

blumi is a local-first, provider-agnostic agentic coding companion: one Rust core, three faces —
a terminal UI, a web UI, and a phone app — all driven by one shared session/event stream.

> ⭐ **Enjoying blumi?** [Star it on GitHub](https://github.com/ankurCES/blumi-cli) — it helps others find the project.

## Pick your setup

| You want to… | Start here |
|---|---|
| Use blumi in your terminal | [Installation](Installation) → [CLI Usage](CLI-Usage) |
| Configure providers / keys / models | [Configuration](Configuration) |
| Drive blumi from your phone | [Gateway](Gateway) → [Mobile App](Mobile-App) |
| Run several machines as one fleet | [Grid (distributed)](Grid) |
| Give blumi memory + understand your code | [Memory & Knowledge](Memory-and-Knowledge) |
| Talk to / hear blumi (voice) | [Voice](Voice) |
| Let the agent edit/rebuild itself | [Self-Management](Self-Management) |
| Hack on blumi | [Development](Development) |
| Something's broken | [Troubleshooting](Troubleshooting) |

## The three common setups

1. **Local (one machine).** Install, `blumi login`, run `blumi` (TUI) or `blumi web`. Nothing
   else needed. → [Installation](Installation), [CLI Usage](CLI-Usage).

2. **Gateway + phone.** Run `blumi serve` as an always-on service on your machine; connect the
   **blugo** app over your Wi-Fi. → [Gateway](Gateway), [Mobile App](Mobile-App).

3. **Grid (many machines).** Install blumi on several machines, give them the same `grid.secret`;
   they auto-discover each other and hand off tasks. Your phone (or any node) drives the fleet. →
   [Grid (distributed)](Grid).

## Conventions used here

- Config lives in **`~/.blumi/settings.json`** (global) and a per-project **`.blumi/`**.
- The gateway service is **`com.blumi.serve`** (launchd, macOS) / **`blumi-serve`** (systemd
  user, Linux).
- Secrets (API keys, the grid secret, the gateway password hash) live in `settings.json`
  (mode `0600`) — never in git.
