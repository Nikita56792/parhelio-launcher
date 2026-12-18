# Parhelio Launcher

Cross-platform desktop downloader and SD card installer for Parhelio Wii U homebrew ports, built with **Rust**, **Tauri v2**, and **React 19 / TypeScript**.

- **Landing page:** [parhelio.ru/#launcher](https://parhelio.ru/#launcher) · [global.parhelio.ru/#launcher](https://global.parhelio.ru/#launcher)
- **Documentation:** [RU](https://parhelio.ru/docs/infrastructure/parhelio-launcher/) · [EN](https://global.parhelio.ru/docs/infrastructure/parhelio-launcher/)

## Overview (`v1.2.4`)

- **8-stream HTTP Range downloader (`src-tauri/src/downloader.rs`, `mirrors.rs`):** splits files ≥ 16 MiB into 8 MiB chunks across up to 8 concurrent streams, probes regional mirrors (`Cloud.ru` / `Cloudflare R2`) by latency, and automatically fails over between mirrors on repeated chunk errors.
- **Cross-platform SD card detection (`src-tauri/src/drives.rs`):** detects removable FAT32/exFAT volumes on macOS, Windows, and Linux and highlights likely Wii U SD cards (`wiiu/apps/`, `install/`).
- **Safe installation & optional WUP decryption (`src-tauri/src/installer.rs`, `decrypt.rs`):**
  - Installs `.wuhb` packages directly to `sd:/wiiu/apps/` and streams `.zip` WUP archives to `sd:/install/<folder>/` with Zip-Slip path sanitization.
  - Supports direct WUP decryption (`decrypt.rs`: `title.tik` / `title.tmd` parsing, AES-128-CBC content decryption, SHA-1 verification, and FST extraction) into standard `code/`, `content/`, `meta/` directories.
- **Live catalog sync (`src/catalog.ts`, `src-tauri/src/catalog.rs`):** ships with an embedded fallback catalog (`public/launcher-catalog.json`) and refreshes over HTTPS with schema validation.
- **Localization & UI (`src/i18n.ts`, `src/App.tsx`):** 6 UI languages (`ru`, `en`, `de`, `fr`, `es`, `ja`), light/dark themes, and install queue management.

## Official `v1.2.4` Releases

Prebuilt binaries are published on [parhelio.ru/#launcher](https://parhelio.ru/#launcher) and [global.parhelio.ru/#launcher](https://global.parhelio.ru/#launcher):

| Platform | File | Size | SHA-256 |
| --- | --- | --- | --- |
| macOS (Apple Silicon) | `Parhelio-Launcher-1.2.4-macos-arm64.dmg` | 4.67 MB (`4,900,505 B`) | `f4812a79e25bd7ea6f4e1b844f94439a231abdb435ffc361d9a2738e27d34c67` |
| Windows (x64) | `Parhelio-Launcher-1.2.4-windows-x64.exe` | 3.71 MB (`3,894,791 B`) | `074f0e3d7009d844d47184b8f12eecba364f8c30bdfbb185617cd27ad7980272` |
| Linux (x64 AppImage) | `Parhelio-Launcher-1.2.4-linux-x64.AppImage` | 84.7 MB (`88,787,448 B`) | `08675fc802101093110ffaf573bdf1c8e0c45b435860580be4f4eda26e8ea043` |

## Building from Source

### Prerequisites

- Node.js 22+ and npm
- Rust stable toolchain (`rustup`)
- On Linux (Debian/Ubuntu), Tauri v2 system libraries:
  ```bash
  sudo apt-get install -y libwebkit2gtk-4.1-dev libgtk-3-dev libayatana-appindicator3-dev librsvg2-dev libssl-dev pkg-config
  ```

### Frontend Build & Rust Unit Tests

```bash
npm ci && npm run build
cargo test --manifest-path src-tauri/Cargo.toml
```

### Local Development & Desktop Bundles

```bash
npx tauri dev
npx tauri build
```

## License

Licensed under the [MIT License](LICENSE).

## Disclaimer

This project is an independent homebrew utility and is not affiliated with, endorsed by, or sponsored by Nintendo Co., Ltd. Wii U is a registered trademark of Nintendo Co., Ltd.
