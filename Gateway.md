# Gateway (`blumi serve`)

`blumi serve` runs blumi as an **always-on background service** so the [blugo](Mobile-App) phone
app (and any browser) can reach the same session over your LAN — REST + SSE with token auth. It
auto-advertises over mDNS (`_blumi._tcp`) so the app discovers it on the same Wi-Fi.

## Commands

```
blumi serve run         # run in the foreground (used by the service + for debugging)
blumi serve pair        # set the password; print the LAN URL + token + QR for blugo
blumi serve install     # install as a background service (launchd/systemd) + auto-start
blumi serve uninstall   # remove the service
blumi serve start       # start the installed service
blumi serve stop        # stop it
blumi serve status      # is it running? URL + pid
```

## Setup (5 minutes)

1. **Find your LAN IP** (the address phones can reach):
   - macOS: `ipconfig getifaddr en0`
   - Linux: `hostname -I | awk '{print $1}'`

2. **Pair** — sets a password and prints the connection details (URL + QR):
   ```sh
   blumi serve pair
   ```

3. **Install as a service** bound to your LAN IP + a port (default `7777`):
   ```sh
   blumi serve install --host 10.0.0.61 --port 7777
   ```
   - **macOS** → a LaunchAgent `~/Library/LaunchAgents/com.blumi.serve.plist`
     (`RunAtLoad` + `KeepAlive` — it restarts on crash and at login).
   - **Linux** → a systemd **user** unit `~/.config/systemd/user/blumi-serve.service`
     (`Restart=always`). For it to run before you log in:
     `loginctl enable-linger $USER`.

4. **Verify**:
   ```sh
   blumi serve status         # → running, http://10.0.0.61:7777, pid …
   curl http://10.0.0.61:7777/api/health   # → {"status":"ok"}
   ```

5. **Connect the app** → [Mobile App](Mobile-App). blugo will list this gateway under "on your
   network"; tap it and enter the password.

## Security

- A non-loopback bind **requires a password** (enforced by construction). `pair` hashes it
  (argon2) into `settings.json`; the raw password is never stored.
- Clients authenticate once (`/api/login`) and reuse a signed bearer token (7-day TTL).
- The mDNS beacon advertises only host/port/name/version + whether auth is required — **never**
  a secret.
- Bind to a trusted LAN interface. Don't port-forward the gateway to the public internet.

## Logs & files

- Logs: `~/.blumi/serve.log`
- Lock file (URL + pid): `~/.blumi/web.lock`

## Foreground / debugging

```sh
blumi serve run --host 10.0.0.61 --port 7777
```
Runs in the terminal (Ctrl+C to stop) — handy for watching logs while you connect the app.

## Messaging-bot gateway (`blumi gateway`)

Distinct from `blumi serve` (which serves blugo + the browser UI), **`blumi gateway`** runs blumi as a
chat bot on **Telegram / Discord / Slack / WhatsApp**. It now has the **same service lifecycle** as
`serve`:

```
blumi gateway run        # run every configured transport in the foreground
blumi gateway install    # install as a background service (launchd/systemd) + auto-start
blumi gateway uninstall  # remove the service
blumi gateway start      # start it
blumi gateway stop       # stop it
blumi gateway status     # service state + configured transports
```

- **`run` / `install` launch every *configured* transport at once** — a transport counts as configured
  once its token(s) are set under [`gateway.*`](Configuration). So set `gateway.telegram.token` (etc.)
  first, then `blumi gateway install`.
- Auto-starts at login and **restarts on crash/reboot** (launchd `KeepAlive` / systemd
  `Restart=always`), exactly like `serve`. Service name: `com.blumi.gateway` (macOS) / `blumi-gateway`
  (Linux). Logs: `~/.blumi/gateway.log`.
- The single-transport commands (`blumi gateway telegram`, `blumi gateway discord`, …) still run **one**
  bot in the foreground — handy for a first test.

> ⚠ Run only **one** instance per bot token. Telegram allows a single long-poll consumer, so **stop any
> foreground `blumi gateway telegram` before installing the service** (two at once = repeated
> `409 Conflict`). If a duplicate ever creeps in (e.g. the same token configured on two grid nodes),
> blumi now **logs a loud `409 Conflict` warning** to `~/.blumi/gateway.log` — `grep -i conflict
> ~/.blumi/gateway.log` to spot a stray bot — instead of silently double-replying. After a
> `curl … install.sh` upgrade, `blumi gateway start` (or
> `launchctl kickstart -k gui/$(id -u)/com.blumi.gateway`) restarts the service on the new binary.

See also: [Grid (distributed)](Grid) to link several gateways, and [Troubleshooting](Troubleshooting).
