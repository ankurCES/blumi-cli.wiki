# Mobile App (blugo)

**blugo** is the blumi phone app — a Flutter client that mirrors the TUI, talking to a
[`blumi serve`](Gateway) gateway over your LAN. It's built for the Pixel 9 Pro Fold (single-pane
in portrait, multi-pane unfolded) but runs on any modern Android device.

| Chat · markdown & code | Approvals · thinking | Control center |
|---|---|---|
| ![chat](https://raw.githubusercontent.com/ankurCES/blumi-cli/main/docs/screenshots/app-chat.png) | ![approval](https://raw.githubusercontent.com/ankurCES/blumi-cli/main/docs/screenshots/app-approval.png) | ![control](https://raw.githubusercontent.com/ankurCES/blumi-cli/main/docs/screenshots/app-control.png) |

## Connect to a gateway

1. On your machine, start a gateway → [Gateway](Gateway):
   ```sh
   blumi serve pair
   blumi serve install --host <LAN-ip>
   ```
2. Open blugo. It auto-discovers gateways on your Wi-Fi (mDNS) under **"on your network"** — tap
   one, or **add by IP** (`host:port`).
3. Enter the gateway password. Done — the same session is live in the TUI, web UI, and phone.

You can **save multiple gateways by name** and switch between them; discovered-but-unsaved ones
show up automatically.

## What's inside

- Streaming chat with **markdown + syntax-highlighted code**, tool cards, and the animated
  **thinking mascot**.
- **Approval / clarify / plan** cards — approve tools (once / session / deny) right from the phone.
- **Sessions** — new / resume; transcript auto-refreshes after each turn (+ pull-to-refresh).
- **Control center** — model, persona, theme, YOLO, and tabs for Status, Tasks, **Grid**, Usage,
  Skills, Memory, and **Voice**.
- **Grid** — delegate a task across your LAN [grid](Grid) right from the phone: pick *all peers* or
  one, type a task, and get each machine's result back (hostname + output + latency). It's a direct
  dispatch, so it works on **any model** — no tool-calling required. See [Grid](Grid).
- **Voice** — TTS (ElevenLabs / OpenAI) and mic→text (Whisper). See [Voice](Voice).

## Install a build

A signed release APK is produced by `flutter build apk --release`. Sideload it:

```sh
adb install -r build/app/outputs/flutter-apk/app-release.apk
```

## Build it yourself

Prereqs: **Flutter 3.44.1** stable, Android SDK + JDK 17 (`flutter doctor` all green).

```sh
cd blugo
flutter pub get
flutter run -d <device>          # debug
flutter build apk --release      # release (signing: see blugo/README.md)
```

Release signing reads `android/key.properties` + a keystore (both gitignored). Full steps are in
[`blugo/README.md`](https://github.com/ankurCES/blumi-cli/blob/main/blugo/README.md).

## Tips

- The app and gateway must be on the **same LAN/Wi-Fi**. If discovery fails, add the gateway by
  IP and check the gateway is `running` (`blumi serve status`).
- Backgrounding the app and returning reconnects automatically (SSE with Last-Event-ID replay).
