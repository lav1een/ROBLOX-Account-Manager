# Roblox Account Manager (macOS ARM64 & Windows x64)

A lightweight, cross-platform desktop application for managing multiple Roblox accounts and launching Roblox directly into any game, server, or private server—without repeatedly logging in and out in your browser.

## Features

- **Multi-Account Management** — Organize multiple Roblox accounts in one clean dark-mode interface with search, custom aliases, notes, and avatar thumbnails.
- **Isolated Browser Login & Cookie Import** — Sign in through an isolated browser window (`.ROBLOSECURITY` is captured automatically without mixing sessions) or paste a `.ROBLOSECURITY` cookie directly.
- **OS-Level Encrypted Storage** — Cookies are encrypted via Electron's `safeStorage` (**macOS Keychain** on macOS, **DPAPI** on Windows) before being stored locally.
- **Session Validation & Auth Ticket** — Verify active sessions (`users.roblox.com`), fetch user headshots (`thumbnails.roblox.com`), and request `X-CSRF-TOKEN` + `rbx-authentication-ticket` (`auth.roblox.com`).
- **One-Click Launch** — Opens the native Roblox client via the `roblox-player:` URL scheme with support for:
  - Launching the Roblox app directly
  - Joining by **Place ID**
  - Joining a specific server via **Job ID**
  - Joining a **Private Server** via Link Code

## Installation

Download the latest build for your platform from **Releases**:

### macOS (Apple Silicon / ARM64)
1. Download `Roblox-Account-Manager-macOS-arm64.dmg`.
2. Open the `.dmg` and drag **Roblox Account Manager.app** into **Applications**.
3. If macOS Gatekeeper blocks the first launch (*unidentified developer*), right-click the app → **Open** (or go to **System Settings → Privacy & Security → Open Anyway**).

### Windows (x64)
1. Download and extract `Roblox-Account-Manager-Windows-x64.zip`.
2. Double-click **`Roblox Account Manager.exe`** to run.
3. If Windows SmartScreen appears, click **More info → Run anyway**.

## Tech Stack

- **Desktop & UI:** Electron (`v33.4.11`), HTML, CSS, Vanilla JavaScript
- **API Integration:** Node.js `fetch` (`users.roblox.com`, `thumbnails.roblox.com`, `auth.roblox.com`)
- **Security:** `contextIsolation: true`, `nodeIntegration: false`, OS-backed encryption (`safeStorage`)

## Build from Source

```bash
npm install
npm start
```

Package installers:
- **macOS `.app` & `.dmg`:** `./build_mac_app.sh && ./build_dmg.sh`
- **Windows x64 `.zip`:** `./build_win_zip.sh`

## Disclaimer

This project is intended for personal account management. Never share your `.ROBLOSECURITY` cookie with anyone.
