# Parhelio Launcher

Cross-platform desktop **Bring-Your-Own-Assets (BYOA)** Wii U port builder and SD card installer, built with **Rust**, **Tauri v2**, and **React 19 / TypeScript**.

> **BYOA-Only Architecture:** Parhelio Launcher v1.5.3 contains **zero direct WUP or WUHB game downloads**. Every Wii U package is compiled locally on your computer from your own legally owned retail game copy using clean-room patch packs and open runtime builders.

- **Landing page:** [parhelio.ru/#launcher](https://parhelio.ru/#launcher) · [global.parhelio.ru/#launcher](https://global.parhelio.ru/#launcher)
- **GitHub Releases:** [Nikita56792/parhelio-launcher/releases](https://github.com/Nikita56792/parhelio-launcher/releases)
- **Standalone per-game builders:** [Nikita56792/parhelio-builders](https://github.com/Nikita56792/parhelio-builders)

## Supported Wii U Ports

| Port | Source Repository | Gameplay Video |
| :--- | :--- | :--- |
| **Animal Crossing: New Horizons** (`Wave W.10.5-safe`) | [`acnh-wiiu-recomp`](https://github.com/Nikita56792/acnh-wiiu-recomp) | [YouTube](https://www.youtube.com/watch?v=qVywyFRl4sI) |
| **Buckshot Roulette** (`Build 127 v55`, TV + GamePad 1v1) | [`buckshot-roulette-wiiu`](https://github.com/Nikita56792/buckshot-roulette-wiiu) | [YouTube](https://www.youtube.com/watch?v=1WbnEluv--U) |
| **Slime Rancher** (`v46`, HD + GamePad Map) | [`slime-rancher-wiiu-port`](https://github.com/Nikita56792/slime-rancher-wiiu-port) | [YouTube](https://www.youtube.com/watch?v=jZNtVjceTlU) |
| **Minecraft: Wii U Edition DualScreen** (`Update v688`) | [`minecraft-wiiu-dualscreen`](https://github.com/Nikita56792/minecraft-wiiu-dualscreen) | — |

## What's New in `v1.5.3`

- **`v1.5.3` Slime Rancher Wii U `v46` Boot Reliability Update:** Updates the Slime Rancher Wii U BYOA runtime to **`v46`** (`962,473,700 B`, SHA-256 `689e5550dec6df1a79d957f883085ed529e6e8f1d5b9f1d6e325ec7da1044c94`), fixing an intermittent infinite boot hang (~2 min+ freeze) after the Monomi Park logo on real Wii U hardware caused by `splashFadeInWaitTime = 0.0f` triggering `0.0f / 0.0f = NaN` in `CompanyLogoScene::Update()` State 5 when `Time.deltaTime == 0.0f` (`vSyncCount = 0`; now `0.01f`), and fixing the missing "Slime Rancher" title logo on the loading screen by presenting 3 VSync-paced frames (`WaitStandaloneStartSplashFrame`) in `StandaloneStart` before synchronous `MainMenu` loading starts.

- **`v1.5.2` Error 157-9999 Guard, FST Ordering & Uncached SD Verification:** Adds Cafe OS `meta/bootMovie.h264` validation (`<= 80 KiB`, SPS-first Annex-B NAL, zero AUD NALs) to prevent ACNH Error `157-9999` and lowers ACNH SD space requirements to `4 GiB` (`128 MiB` overwrite floor) for 8 GB SD cards; enforces canonical WUP FST ordering (`code`, `meta`, `content`; files before subdirectories); verifies every written WUP (`title.cert`/`title.tik`/`title.tmd`/FST/H0–H3 Merkle trees), `.wuhb`, and unpacked install via uncached storage read-back (`F_NOCACHE` / `POSIX_FADV_DONTNEED`) before atomic commit; automatically cleans macOS AppleDouble (`._*`) and `.DS_Store` metadata junk on external SD cards; adds Wii U key auto-discovery and expanded Buckshot Roulette embedded Godot 4 PCK detection.

- **`v1.5.1` Hardening & Reliability:** Accurate 1x progress reporting with distinct write/verify pass labels, strict ACNH Fast Runtime Update checkpoint guards across kit/runtime upgrades, cached `ffmpeg`/`ffprobe` binary verification in builder kits, Wii U Common Key / `otp.bin` preflight guards before WUP packing, modal-local output target selection, and expanded headless `parhelio-byoa-cli` options.

- **100% Bring-Your-Own-Assets (BYOA) Local Pipeline:** Legacy direct game-package downloaders (`downloader.rs`, `installer.rs`) and catalog package URLs (`"packages": []`) have been removed. All supported titles are built locally from your own retail files and streamed directly to a Wii U SD card or output folder.
- **Keyless Local Builds for Buckshot Roulette & Slime Rancher:**
  - **Buckshot Roulette (`Build 127 v55`):** Pure-Rust local conversion from your own PC copy (Steam / itch.io, SP or MP) into `.wuhb`, WUP, or unpacked format — **no Wii U Common Key or `otp.bin` required** ([repo](https://github.com/Nikita56792/buckshot-roulette-wiiu) · [gameplay](https://www.youtube.com/watch?v=1WbnEluv--U)).
  - **Slime Rancher (`v46`):** Local HD + GamePad Map build from your own PC copy (Steam, GOG, or Epic) into installable WUP or unpacked format — **no Wii U Common Key or `otp.bin` required** ([repo](https://github.com/Nikita56792/slime-rancher-wiiu-port) · [gameplay](https://www.youtube.com/watch?v=jZNtVjceTlU)).
- **Minecraft: Wii U Edition DualScreen Co-op Patching (`Update v688`):** Patches your own retail Wii U Game + Update v688 copy locally into a DualScreen Co-op build (TV 1080p AMD CAS + GamePad 480p, scaled touch UI, split AX audio on Core 2) with `.wuhb`, WUP, or unpacked output ([repo](https://github.com/Nikita56792/minecraft-wiiu-dualscreen)).
- **Animal Crossing: New Horizons Clean-Room Pipeline (`W.10.5-safe-nolog`):** Dedicated 3-step clean-room builder that ingests your own Nintendo Switch v1.0.0 copy (`.xci`, `.nsp`, `.nsz`, `.xcz`, `.nca`, unpacked folder, `.zip`, or `.7z`), downloads and verifies the clean-room runtime kit (`W.10.5-safe-nolog`), and produces an installable Wii U WUP or unpacked package ([repo](https://github.com/Nikita56792/acnh-wiiu-recomp) · [gameplay](https://www.youtube.com/watch?v=qVywyFRl4sI)).
- **Merged `v1.2.5` HTTP & Mirror Failover Engine (`src-tauri/src/mirrors.rs`):** Retains and extends the hardened mirror stack for fetching clean-room patch packs (`.ppack`) and builder kits — bidirectional mirror failover between regional mirrors (`Cloud.ru` / `Cloudflare R2`), 512 KiB throughput + latency probing with `Accept-Encoding: identity`, strict HTTP `Content-Range` validation, SHA-256 verification, and mirror demotion on faults.
- **SD Card Auto-Detection & Live Progress (`src-tauri/src/drives.rs`):** Automatically detects removable FAT32/exFAT volumes across macOS, Windows, and Linux, highlights likely Wii U SD cards (`wiiu/apps/`, `install/`), reports granular build/pack/write progress, blocks accidental window close during active writes, and supports safe drive ejection.
- **Headless CLI & Standalone Builders:** Ships with pure-Rust CLI targets (`parhelio-byoa-cli`, `parhelio-minecraft-builder`, `parhelio-buckshot-builder`, `parhelio-slime-builder`, `acnh-wiiu-builder`) and standalone per-game Tauri configurations (also published individually in [Nikita56792/parhelio-builders](https://github.com/Nikita56792/parhelio-builders)).
- **Localization & Themes (`src/i18n.ts`):** 6 UI languages (`ru`, `en`, `de`, `fr`, `es`, `ja`) with light/dark themes and live HTTPS catalog validation (`public/launcher-catalog.json`).

## Downloads

Prebuilt desktop installers (macOS `.dmg`, Windows `.exe`, Linux `.AppImage` & `.deb`) and `parhelio-byoa-cli` binaries with `SHA256SUMS.txt` are published on:

- **GitHub Releases (`v1.5.3`):** [github.com/Nikita56792/parhelio-launcher/releases/tag/v1.5.3](https://github.com/Nikita56792/parhelio-launcher/releases/tag/v1.5.3)
- **Official mirrors:** [parhelio.ru/#launcher](https://parhelio.ru/#launcher) · [global.parhelio.ru/#launcher](https://global.parhelio.ru/#launcher)

### Verified `v1.5.3` GUI Installers (`SHA-256`)

| Platform | File | Size | SHA-256 |
| :--- | :--- | :--- | :--- |
| **macOS** (`arm64` `.dmg`) | `Parhelio-Launcher-1.5.3-macos-arm64.dmg` | `6.22 MiB` (`6,517,118 B`) | `f46898be9d61652df0aed1b04149ce491ce031e5dd3ed93c2b9c4fba645c581c` |
| **Windows** (`x64` NSIS `.exe`) | `Parhelio-Launcher-1.5.3-windows-x64.exe` | `5.04 MiB` (`5,287,099 B`) | `3d54d2986fbb375f672575df61e50ac1196d97ccc48413d30dbd1b1b003ca7dc` |
| **Linux** (`x64` `.AppImage`) | `Parhelio-Launcher-1.5.3-linux-x64.AppImage` | `81.46 MiB` (`85,416,440 B`) | `5eaad5791c236d10e1a45a82d46b6b15b3c4f187b6b1c35bd26e475eea06c370` |
| **Linux** (`x64` `.deb`) | `Parhelio-Launcher-1.5.3-linux-x64.deb` | `6.99 MiB` (`7,331,324 B`) | `4bc36d89a49e9bc07ddebbdf9313c544fe1912fd448d9ed80d161d606a862026` |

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
