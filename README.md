# Parhelio Launcher

Cross-platform desktop **Bring-Your-Own-Assets (BYOA)** Wii U port builder and SD card installer, built with **Rust**, **Tauri v2**, and **React 19 / TypeScript**.

> **BYOA-Only Architecture:** Parhelio Launcher v1.5.0 contains **zero direct WUP or WUHB game downloads**. Every Wii U package is compiled locally on your computer from your own legally owned retail game copy using clean-room patch packs and open runtime builders.

- **Landing page:** [parhelio.ru/#launcher](https://parhelio.ru/#launcher) · [global.parhelio.ru/#launcher](https://global.parhelio.ru/#launcher)
- **GitHub Releases:** [Nikita56792/parhelio-launcher/releases](https://github.com/Nikita56792/parhelio-launcher/releases)
- **Standalone per-game builders:** [Nikita56792/parhelio-builders](https://github.com/Nikita56792/parhelio-builders)

## What's New in `v1.5.0`

- **100% Bring-Your-Own-Assets (BYOA) Local Pipeline:** Legacy direct game-package downloaders (`downloader.rs`, `installer.rs`) and catalog package URLs (`"packages": []`) have been removed. All supported titles are built locally from your own retail files and streamed directly to a Wii U SD card or output folder.
- **Keyless Local Builds for Buckshot Roulette & Slime Rancher:**
  - **Buckshot Roulette (`Build 127 v55`):** Pure-Rust local conversion from your own PC copy (Steam / itch.io, SP or MP) into `.wuhb`, WUP, or unpacked format — **no Wii U Common Key or `otp.bin` required**.
  - **Slime Rancher (`v45`):** Local HD + GamePad Map build from your own PC copy (Steam, GOG, or Epic) into installable WUP or unpacked format — **no Wii U Common Key or `otp.bin` required**.
- **Minecraft: Wii U Edition DualScreen Co-op Patching (`Update v688`):** Patches your own retail Wii U Game + Update v688 copy locally into a DualScreen Co-op build (TV 1080p AMD CAS + GamePad 480p, scaled touch UI, split AX audio on Core 2) with `.wuhb`, WUP, or unpacked output.
- **Animal Crossing: New Horizons Clean-Room Pipeline (`W.10.4-safe-nolog`):** Dedicated 3-step clean-room builder that ingests your own Nintendo Switch v1.0.0 copy (`.xci`, `.nsp`, `.nsz`, `.xcz`, `.nca`, unpacked folder, `.zip`, or `.7z`), downloads and verifies the clean-room runtime kit (`W.10.4-safe-nolog`), and produces an installable Wii U WUP or unpacked package.
- **Merged `v1.2.5` HTTP & Mirror Failover Engine (`src-tauri/src/mirrors.rs`):** Retains and extends the hardened mirror stack for fetching clean-room patch packs (`.ppack`) and builder kits — bidirectional mirror failover between regional mirrors (`Cloud.ru` / `Cloudflare R2`), 512 KiB throughput + latency probing with `Accept-Encoding: identity`, strict HTTP `Content-Range` validation, SHA-256 verification, and mirror demotion on faults.
- **SD Card Auto-Detection & Live Progress (`src-tauri/src/drives.rs`):** Automatically detects removable FAT32/exFAT volumes across macOS, Windows, and Linux, highlights likely Wii U SD cards (`wiiu/apps/`, `install/`), reports granular build/pack/write progress, blocks accidental window close during active writes, and supports safe drive ejection.
- **Headless CLI & Standalone Builders:** Ships with pure-Rust CLI targets (`parhelio-byoa-cli`, `parhelio-minecraft-builder`, `parhelio-buckshot-builder`, `parhelio-slime-builder`, `acnh-wiiu-builder`) and standalone per-game Tauri configurations (also published individually in [Nikita56792/parhelio-builders](https://github.com/Nikita56792/parhelio-builders)).
- **Localization & Themes (`src/i18n.ts`):** 6 UI languages (`ru`, `en`, `de`, `fr`, `es`, `ja`) with light/dark themes and live HTTPS catalog validation (`public/launcher-catalog.json`).

## Downloads

Prebuilt desktop installers (macOS `.dmg`, Windows `.exe`, Linux `.AppImage` & `.deb`) and `parhelio-byoa-cli` binaries with `SHA256SUMS.txt` are published on:

- **GitHub Releases (`v1.5.0`):** [github.com/Nikita56792/parhelio-launcher/releases/tag/v1.5.0](https://github.com/Nikita56792/parhelio-launcher/releases/tag/v1.5.0)
- **Official mirrors:** [parhelio.ru/#launcher](https://parhelio.ru/#launcher) · [global.parhelio.ru/#launcher](https://global.parhelio.ru/#launcher)

### Verified `v1.5.0` GUI Installers (`SHA-256`)

| Platform | File | Size | SHA-256 |
| :--- | :--- | :--- | :--- |
| **macOS** (`arm64` `.dmg`) | `Parhelio-Launcher-1.5.0-macos-arm64.dmg` | `6.13 MiB` (`6,426,234 B`) | `f65de364c35cadc4cbdcedff62158efbd5ff2c1a4a370f49abd6d5eac76e73fe` |
| **Windows** (`x64` NSIS `.exe`) | `Parhelio-Launcher-1.5.0-windows-x64.exe` | `4.97 MiB` (`5,210,278 B`) | `d60d19db47a7a65112cd6adc99a32fbbb7434c667b53c16a19ee749e19072393` |
| **Linux** (`x64` `.AppImage`) | `Parhelio-Launcher-1.5.0-linux-x64.AppImage` | `81.39 MiB` (`85,342,712 B`) | `f4eb82f21e8ab7406433a49176d2b6cfa612abe44c8b3741cfc00f6b93aaec81` |
| **Linux** (`x64` `.deb`) | `Parhelio-Launcher-1.5.0-linux-x64.deb` | `6.90 MiB` (`7,237,818 B`) | `f83d6278939acb92bcea2829a90b3e8cc09b6043d8d3d04f04da0b880e83db9d` |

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
