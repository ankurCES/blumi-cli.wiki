# Self-Management

blumi can evolve itself: author its own skills, edit its own config (validated), and reload in
place to apply both — no restart, conversation preserved. These are agent **tools** the model
calls during a turn; just ask it in chat ("add a skill for …", "set llm.temperature to 0.3 and
reload").

> **Status:** the self-management *tools* below are live. Triggering them directly from the
> **phone app** (buttons for reload / restart / edit config / build skills) and a
> **restart-the-gateway** capability are rolling out incrementally.

## The tools

### `self_config` — edit settings

Reads/writes `~/.blumi/settings.json` by dotted key, and can add personas. Every change is
**validated** (it must deserialize as a valid config) before an atomic write, so a bad edit is
rejected rather than corrupting your config.

> Process-level settings (bind host/port, the gateway password, the grid identity) are read once
> at startup, so changing them needs a **restart**, not just a reload.

### `manage_skill` — author skills

Create / update / delete a `SKILL.md` under `~/.blumi/skills/<name>/`. Skills are
progressive-disclosure instructions: their name + description sit in the system prompt; the agent
loads the full body on demand. See `blumi skills` and [CLI Usage](CLI-Usage).

### `reload_self` — apply changes in place

Emits a reload: blumi re-reads `settings.json`, re-scans skills, and rebuilds the session **seeded
from the current conversation** (messages, todos, token counts preserved). Use it after
`self_config` / `manage_skill`.

## Self-recovery

The always-on gateway is supervised: launchd `KeepAlive` (macOS) and systemd `Restart=always`
(Linux) **auto-restart it on crash**. That's crash recovery for free — see [Gateway](Gateway).
For a wedged-but-alive session, a reload (above) rebuilds it without losing the conversation.

## Safety

- Config writes are validated + atomic (temp file → rename), mode `0600`.
- Skill names are slug-jailed (no path traversal).
- These tools are powerful; under non-YOLO sessions, mutating actions still surface an approval
  card. Keep destructive operations behind "ask" in your [permissions](Configuration).
