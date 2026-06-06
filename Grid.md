# Grid (distributed)

A **grid** is several `blumi serve` gateways on a LAN that share one **secret**. Same secret =
same grid. Nodes auto-discover each other and the *orchestrator* (the node your phone connects to)
hands tasks off to peers, which execute them on **their own runtime/workspace** and stream results
back. Run a fleet of machines as one — and when compute is expensive, none of it sits idle.

> **Status: live.** Peer discovery (mDNS + optional static peers), per-machine **task delegation**
> from the phone (blugo **Grid** tab), the chat-driven **`grid_dispatch`** tool, and the
> distributed **`blumi loop`** all work today. Every result is tagged with the machine that ran it.

<p align="center">
  <img src="https://raw.githubusercontent.com/ankurCES/blumi-cli/main/docs/diagrams/grid-flow.gif" alt="Animated network flow of grid task execution: blugo to orchestrator to peers and back" width="860"><br>
  <em>Grid task execution — a task from <strong>blugo</strong> fans out across the grid and the results return, tagged by machine.</em>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/ankurCES/blumi-cli/main/docs/screenshots/grid-desk.jpg" alt="blumi running at once across a MacBook Air, a MacBook Pro, a Linux laptop, and a foldable phone" width="820">
</p>

## Trust model

- One shared **`grid.secret`** on every node. Holding the secret = membership.
- The secret is **never** advertised over mDNS — only a non-reversible `grid_id` digest is, so
  peers recognize same-grid nodes without exposing the secret. (Same secret ⇒ same `grid_id`.)
- Keep the secret in `settings.json` (mode `0600`) or inject it via `BLUMI_GRID__SECRET`.
- Node-to-node grid traffic is authenticated by the shared secret via the `X-Blumi-Grid` header
  (separate from the human password browsers/the app use). Keep nodes on a trusted LAN.

## Set up a grid (3-machine example)

On **each** machine (mixing macOS + Linux is fine):

1. Install blumi → [Installation](Installation) and configure a provider → [Configuration](Configuration).
2. Enable the grid with the **same** secret. In `~/.blumi/settings.json`:
   ```json
   "grid": {
     "enabled": true,
     "secret": "one-shared-secret-for-the-whole-grid",
     "node_name": "mac-mini",
     "peers": ["10.0.0.150:7777", "10.0.0.113:7777"]
   }
   ```
   …or via env (e.g. in the service environment): `BLUMI_GRID__SECRET=one-shared-secret`.
3. Run the gateway as a service → [Gateway](Gateway):
   ```sh
   blumi serve install --host <this-machine-LAN-ip>
   ```
4. **Restart the gateway** after editing settings so it re-reads the grid config:
   - macOS: `launchctl kickstart -k gui/$(id -u)/com.blumi.serve`
   - Linux: `systemctl --user restart blumi-serve`

Nodes with the same secret find each other on the LAN automatically.

### Discovery: mDNS vs. static peers

- **mDNS** (`_blumi._tcp`) is automatic on a normal LAN — leave `peers` empty.
- **Static peers** (`peers: ["IP:port", …]`) are for networks where multicast is blocked — or after
  a fresh ad-hoc code-sign on macOS resets the Local-Network permission (which silences mDNS).
  Static peers are mDNS-independent: list each *other* node's `IP:port` and discovery is instant on
  gateway start. A node that's both statically listed **and** mDNS-discovered is de-duplicated by
  `host:port` (the friendly mDNS name wins).

### Config fields

| Field | Meaning |
|---|---|
| `enabled` | Master switch. Off = no discovery, no `/api/grid/*`. |
| `secret` | Shared secret. Empty while `enabled` = fail closed (no grid). |
| `grid_id` | Optional explicit grid id; blank = derived digest of the secret. |
| `node_name` | Friendly label for this node in the peer list / UI. Blank = hostname. |
| `peers` | Optional `["IP:port", …]` static peers for mDNS-independent discovery. |

## Verify discovery

From any node (authenticated), list the peers it can see — or just open blugo → Control Center →
**Grid**, which lists live peers:

```sh
curl -H "Authorization: Bearer <token>" http://<node-ip>:7777/api/grid/peers
```
```json
{
  "self":  { "node_name": "mac-mini", "grid_id": "a1b2c3d4e5f6", "version": "0.1.0" },
  "peers": [
    { "id": "linux-box._blumi._tcp.local.", "name": "linux-box",
      "host": "10.0.0.7", "port": 7777, "online": true, "grid_id": "a1b2c3d4e5f6" }
  ]
}
```

`GET /api/grid/metrics` aggregates each peer's live node metrics (tasks + tokens + **accelerator**)
for the same view, with a **strongest peer** summary.

## GPU-aware embedding offload

Each node reports its **accelerator** in `/api/grid/metrics` and the grid ranks a strongest peer
(**CUDA > Apple CoreML > CPU**). A CPU-only node can put that to work: set

```json
"embeddings": { "backend": "grid" }
```

and it **offloads embedding to the strongest GPU peer** via a secret-authed `POST /api/grid/embed`
(the same `X-Blumi-Grid` trust as the rest of the grid), with a TTL-cached peer choice and a
**local/FTS5 fallback** when no peer is up. So a lean Linux box can ride a Mac (CoreML) or CUDA peer
for vectors without building the heavy embedder locally. See
[Memory & Knowledge → GPU acceleration](Memory-and-Knowledge#gpu-acceleration).

## How a turn flows

The TUI, web UI, and blugo are all renderers of one **UI-agnostic core**: a turn flows
**Command → session actor → tools → grid**, and streams back as **Events** that re-render every
surface. `grid_dispatch` (and the deterministic `/api/grid/delegate`) are just tools/endpoints that
hand a prompt to the grid client.

<p align="center">
  <img src="https://raw.githubusercontent.com/ankurCES/blumi-cli/main/docs/diagrams/tui-architecture.png" alt="blumi TUI architecture and request/response process flow" width="900">
</p>

## Delegating work across the grid

Three ways to spread work over the grid. Every result is tagged with the machine (hostname + OS)
that produced it, and live runs stream into any TUI/blugo via `/remote` attach.

### 1. From the phone — blugo's **Grid** tab  *(deterministic, works on any model)*

Open blugo → **Control Center → Grid**:

- **Live peers** — every node currently in the grid.
- **Run on** — pick **all peers (broadcast)** or one specific peer.
- Type a task, tap **Delegate over grid** → each machine runs it as one turn and reports back —
  hostname, output, and latency — in per-machine result cards.

This goes through `POST /api/grid/delegate`, a **direct dispatch**: it does *not* rely on the model
deciding to call a tool, so it works even with smaller local models.

<p align="center">
  <img src="https://raw.githubusercontent.com/ankurCES/blumi-cli/main/docs/screenshots/grid-delegate-tab.jpg" alt="blugo Grid delegation tab with per-machine results" width="300">
</p>

### 2. From chat — the **`grid_dispatch`** tool

In any chat (TUI, web, or blugo) the agent can call `grid_dispatch` to run a prompt on a peer
(round-robin or named) and bring the result back, collating a multi-machine answer in one reply —
great for "compare this across my machines" asks. *(Needs a model that reliably calls tools; for a
guaranteed run regardless of model, use the Grid tab above.)*

<p align="center">
  <img src="https://raw.githubusercontent.com/ankurCES/blumi-cli/main/docs/screenshots/grid-dispatch-phone.jpg" alt="grid_dispatch fan-out across peers in blugo" width="290">
  &nbsp;
  <img src="https://raw.githubusercontent.com/ankurCES/blumi-cli/main/docs/screenshots/grid-leaderboard-phone.jpg" alt="per-machine grid benchmark leaderboard" width="290">
</p>

### 3. Distributed task board — **`blumi loop`** (grid mode)

The orchestrator owns the [task board](CLI-Usage#task-board--autonomous-loop). In grid mode the
loop round-robins board tasks across live peers, claims each with the executing peer as `owner`,
runs it on that peer, and advances it — so the TUI board and the blugo task list show which tasks
are **remote** and on which node. Start it with `POST /api/loop/start {"mode":"grid"}`.

Tasks must be **self-contained**: a peer runs in its own workspace, so name the repo/branch/paths
in the task rather than assuming "the current directory."

## Watch it execute

The same job runs live on each peer — attach a TUI to any gateway with `/remote self` to watch
(each peer needs a `self` remote pointing at its **own** LAN IP, e.g. `http://10.0.0.7:7777`):

<p align="center">
  <img src="https://raw.githubusercontent.com/ankurCES/blumi-cli/main/docs/screenshots/grid-tui-mac.png" alt="blumi TUI executing on the macOS (Apple Silicon) peer" width="420">
  &nbsp;
  <img src="https://raw.githubusercontent.com/ankurCES/blumi-cli/main/docs/screenshots/grid-tui-linux.png" alt="blumi TUI executing on the Linux (x86_64) peer" width="420">
</p>

For a full hands-on walkthrough, see **[Grid Demo](Grid-Demo)**.

## Notes & limits

- The gateway's **first outbound call right after a restart** can fail instantly (cold HTTP
  connector / macOS Local-Network warm-up); it succeeds on the next call.
- Rotating the secret = restart every node with the new value (identity + discovery are set at
  startup).
- Keep nodes on a trusted LAN; the grid is not designed to be exposed to the public internet.
