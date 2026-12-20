# Parhelio Launcher

Cross-platform desktop **Bring-Your-Own-Assets (BYOA)** Wii U port builder and SD card installer, built with **Rust**, **Tauri v2**, and **React 19 / TypeScript**.

> **BYOA-Only Architecture:** Parhelio Launcher v1.5.1 contains **zero direct WUP or WUHB game downloads**. Every Wii U package is compiled locally on your computer from your own legally owned retail game copy using clean-room patch packs and open runtime builders.

- **Landing page:** [parhelio.ru/#launcher](https://parhelio.ru/#launcher) · [global.parhelio.ru/#launcher](https://global.parhelio.ru/#launcher)
- **GitHub Releases:** [Nikita56792/parhelio-launcher/releases](https://github.com/Nikita56792/parhelio-launcher/releases)
- **Standalone per-game builders:** [Nikita56792/parhelio-builders](https://github.com/Nikita56792/parhelio-builders)

## Supported Wii U Ports

| Port | Source Repository | Gameplay Video |
| :--- | :--- | :--- |
| **Animal Crossing: New Horizons** (`Wave W.10.5-safe`) | [`acnh-wiiu-recomp`](https://github.com/Nikita56792/acnh-wiiu-recomp) | [YouTube](https://www.youtube.com/watch?v=qVywyFRl4sI) |
| **Buckshot Roulette** (`Build 127 v55`, TV + GamePad 1v1) | [`buckshot-roulette-wiiu`](https://github.com/Nikita56792/buckshot-roulette-wiiu) | [YouTube](https://www.youtube.com/watch?v=1WbnEluv--U) |
| **Slime Rancher** (`v45`, HD + GamePad Map) | [`slime-rancher-wiiu-port`](https://github.com/Nikita56792/slime-rancher-wiiu-port) | [YouTube](https://www.youtube.com/watch?v=jZNtVjceTlU) |
| **Minecraft: Wii U Edition DualScreen** (`Update v688`) | [`minecraft-wiiu-dualscreen`](https://github.com/Nikita56792/minecraft-wiiu-dualscreen) | — |

## What's New in `v1.5.1`

- **`v1.5.1` Hardening & Reliability:** Accurate 1x progress reporting with distinct write/verify pass labels, strict ACNH Fast Runtime Update checkpoint guards across kit/runtime upgrades, cached `ffmpeg`/`ffprobe` binary verification in builder kits, Wii U Common Key / `otp.bin` preflight guards before WUP packing, modal-local output target selection, and expanded headless `parhelio-byoa-cli` options.

- **100% Bring-Your-Own-Assets (BYOA) Local Pipeline:** Legacy direct game-package downloaders (`downloader.rs`, `installer.rs`) and catalog package URLs (`"packages": []`) have been removed. All supported titles are built locally from your own retail files and streamed directly to a Wii U SD card or output folder.
- **Keyless Local Builds for Buckshot Roulette & Slime Rancher:**
  - **Buckshot Roulette (`Build 127 v55`):** Pure-Rust local conversion from your own PC copy (Steam / itch.io, SP or MP) into `.wuhb`, WUP, or unpacked format — **no Wii U Common Key or `otp.bin` required** ([repo](https://github.com/Nikita56792/buckshot-roulette-wiiu) · [gameplay](https://www.youtube.com/watch?v=1WbnEluv--U)).
  - **Slime Rancher (`v45`):** Local HD + GamePad Map build from your own PC copy (Steam, GOG, or Epic) into installable WUP or unpacked format — **no Wii U Common Key or `otp.bin` required** ([repo](https://github.com/Nikita56792/slime-rancher-wiiu-port) · [gameplay](https://www.youtube.com/watch?v=jZNtVjceTlU)).
- **Minecraft: Wii U Edition DualScreen Co-op Patching (`Update v688`):** Patches your own retail Wii U Game + Update v688 copy locally into a DualScreen Co-op build (TV 1080p AMD CAS + GamePad 480p, scaled touch UI, split AX audio on Core 2) with `.wuhb`, WUP, or unpacked output ([repo](https://github.com/Nikita56792/minecraft-wiiu-dualscreen)).
- **Animal Crossing: New Horizons Clean-Room Pipeline (`W.10.5-safe-nolog`):** Dedicated 3-step clean-room builder that ingests your own Nintendo Switch v1.0.0 copy (`.xci`, `.nsp`, `.nsz`, `.xcz`, `.nca`, unpacked folder, `.zip`, or `.7z`), downloads and verifies the clean-room runtime kit (`W.10.5-safe-nolog`), and produces an installable Wii U WUP or unpacked package ([repo](https://github.com/Nikita56792/acnh-wiiu-recomp) · [gameplay](https://www.youtube.com/watch?v=qVywyFRl4sI)).
- **Merged `v1.2.5` HTTP & Mirror Failover Engine (`src-tauri/src/mirrors.rs`):** Retains and extends the hardened mirror stack for fetching clean-room patch packs (`.ppack`) and builder kits — bidirectional mirror failover between regional mirrors (`Cloud.ru` / `Cloudflare R2`), 512 KiB throughput + latency probing with `Accept-Encoding: identity`, strict HTTP `Content-Range` validation, SHA-256 verification, and mirror demotion on faults.
- **SD Card Auto-Detection & Live Progress (`src-tauri/src/drives.rs`):** Automatically detects removable FAT32/exFAT volumes across macOS, Windows, and Linux, highlights likely Wii U SD cards (`wiiu/apps/`, `install/`), reports granular build/pack/write progress, blocks accidental window close during active writes, and supports safe drive ejection.
- **Headless CLI & Standalone Builders:** Ships with pure-Rust CLI targets (`parhelio-byoa-cli`, `parhelio-minecraft-builder`, `parhelio-buckshot-builder`, `parhelio-slime-builder`, `acnh-wiiu-builder`) and standalone per-game Tauri configurations (also published individually in [Nikita56792/parhelio-builders](https://github.com/Nikita56792/parhelio-builders)).
- **Localization & Themes (`src/i18n.ts`):** 6 UI languages (`ru`, `en`, `de`, `fr`, `es`, `ja`) with light/dark themes and live HTTPS catalog validation (`public/launcher-catalog.json`).

## Downloads

Prebuilt desktop installers (macOS `.dmg`, Windows `.exe`, Linux `.AppImage` & `.deb`) and `parhelio-byoa-cli` binaries with `SHA256SUMS.txt` are published on:

- **GitHub Releases (`v1.5.1`):** [github.com/Nikita56792/parhelio-launcher/releases/tag/v1.5.1](https://github.com/Nikita56792/parhelio-launcher/releases/tag/v1.5.1)
- **Official mirrors:** [parhelio.ru/#launcher](https://parhelio.ru/#launcher) · [global.parhelio.ru/#launcher](https://global.parhelio.ru/#launcher)

### Verified `v1.5.1` GUI Installers (`SHA-256`)

| Platform | File | Size | SHA-256 |
| :--- | :--- | :--- | :--- |
| **macOS** (`arm64` `.dmg`) | `Parhelio-Launcher-1.5.1-macos-arm64.dmg` | `6.19 MiB` (`6,490,939 B`) | `5f36cf36451f3c3db49e8a5093edda82ec21a7b4c185bd7d564351d8832a355b` |
| **Windows** (`x64` NSIS `.exe`) | `Parhelio-Launcher-1.5.1-windows-x64.exe` | `5.00 MiB` (`5,242,245 B`) | `0a84ec856a8bf0b8f5fba70aee4c5e38e5f5e29fe47bba5175b67628a7c8c429` |
| **Linux** (`x64` `.AppImage`) | `Parhelio-Launcher-1.5.1-linux-x64.AppImage` | `81.40 MiB` (`85,359,096 B`) | `6dd32f155ff2f3e09e5f7015fa268438d62edec64f95e97b2550af3e9b21650f` |
| **Linux** (`x64` `.deb`) | `Parhelio-Launcher-1.5.1-linux-x64.deb` | `6.94 MiB` (`7,275,320 B`) | `94008d3988ac04c3fee53d036b08275c46da84e928162eb246d02c977d4f8f54` |

If you prefer a single-game standalone builder app instead of the unified launcher, see [Nikita56792/parhelio-builders](https://github.com/Nikita56792/parhelio-builders).

## Building from Source

### Prerequisites

- Node.js 22+ and npm
- Rust stable toolchain (`rustup`, MSRV `1.88+`)
- On Linux (Debian/Ubuntu), Tauri v2 system libraries:
  ```bash
  sudo apt-get install -y \
    libwebkit2gtk-4.1-dev \
    libgtk-3-dev \
    libayatana-appindicator3-dev \
    librsvg2-dev \
    libssl-dev \
    pkg-config
  ```

### Frontend Build & Rust Unit Tests

```bash
npm ci && npm run build
cargo test --manifest-path src-tauri/Cargo.toml --lib
```

### Headless CLI Binaries (Pure Rust, No WebView Required)

```bash
VCPKGRS_DISABLE=1 cargo build \
  --manifest-path src-tauri/Cargo.toml \
  --release \
  --no-default-features \
  --features cli-bins \
  --bins
```

### Local Development & Desktop Bundles

```bash
npx tauri dev
VCPKGRS_DISABLE=1 npx tauri build
```

## License

Licensed under the [MIT License](LICENSE).

## Disclaimer

This project is an independent homebrew utility and is not affiliated with, endorsed by, or sponsored by Nintendo Co., Ltd. Wii U and Nintendo Switch are registered trademarks of Nintendo Co., Ltd. No copyrighted game assets are distributed by this repository or its releases; users must supply their own legally obtained copies.
