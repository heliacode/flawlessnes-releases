# FlawlessNES — Releases

Public binary releases for [FlawlessNES](https://www.flawlessnes.com),
an Electron-based retro NES challenges launcher.

## Download

Grab the latest installer for your platform from the
[**Releases**](https://github.com/heliacode/flawlessnes-releases/releases/latest)
page:

| Platform | File |
|---|---|
| Windows | `RetroChallenges-Setup-<version>.exe` |
| macOS   | `RetroChallenges-<version>.dmg` |
| Linux   | `RetroChallenges-<version>.AppImage` |

## What lives here vs. where

This repo holds **only** the built installers + auto-update metadata
(`latest.yml`, `latest-mac.yml`, `latest-linux.yml`, `*.blockmap`).
It is intentionally public so anonymous downloads work and the in-app
auto-updater can fetch without authentication.

| Repo | What | Visibility |
|---|---|---|
| [`heliacode/RetroChallenges`](https://github.com/heliacode/RetroChallenges) | Electron app source | private |
| [`heliacode/retrochallenges-leaderboard`](https://github.com/heliacode/retrochallenges-leaderboard) | Next.js website at flawlessnes.com | private |
| [`heliacode/retrochallenges-assets`](https://github.com/heliacode/retrochallenges-assets) | Lua scripts + savestates + ROM box-art | public |
| **`heliacode/flawlessnes-releases`** (this repo) | **Built installers** | **public** |

## Release process

The `Manual Build and Release` workflow in the (private) source repo
builds installers across Windows/macOS/Linux runners and pushes them
here as a GitHub Release. See `.github/workflows/manual_release.yml`
in the source repo for the wire-up.
