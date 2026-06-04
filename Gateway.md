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

See also: [Grid (distributed)](Grid) to link several gateways, and [Troubleshooting](Troubleshooting).
