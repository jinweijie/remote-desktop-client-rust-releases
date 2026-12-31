# remote-desktop-client-rust

Cross-platform **Rust + GPUI** end-to-end encrypted remote desktop host & controller application targeting **Windows (`x86_64`)**, **macOS (`arm64`, `x86_64`)**, and **Linux (`x86_64`)**.

Pairs with the self-hosted [`remote-desktop-rust`](https://github.com/jinweijie/remote-desktop-rust-releases) rendezvous/relay server and [`remote-desktop-android`](https://github.com/jinweijie/remote-desktop-android-releases) mobile client.

## Download

Download the latest release archives and `SHA256SUMS-*.txt` from the **[Releases page](https://github.com/jinweijie/remote-desktop-client-rust-releases/releases/latest)**:

- **Windows (`x86_64`)**: `remote-desktop-client-rust-v*-windows-x86_64.zip`
- **macOS Apple Silicon (`arm64`)**: `remote-desktop-client-rust-v*-macos-arm64.zip`
- **macOS Intel (`x86_64`)**: `remote-desktop-client-rust-v*-macos-x86_64.zip`
- **Linux (`x86_64`)**: `remote-desktop-client-rust-v*-linux-x86_64.tar.gz`

Verify downloads with `sha256sum -c SHA256SUMS-*.txt` (or `Get-FileHash` on Windows).

## Features

- **Dual Host + Controller in One Binary**: Share your desktop via a 9-digit Ed25519-bound Peer ID or connect directly over LAN (`ip:port`).
- **End-to-End Encryption & Fast Transport**: Noise `XX` E2EE crypto, multi-stream QUIC direct connections + zero-knowledge WebSocket relay fallback, and hybrid `TileDelta` + `OpenH264` video streaming.
- **Desktop UI**:
  - Main Dashboard (`Home`, `Recent`, `Favorites`, `LAN`, `Settings`), one-click ID/password copy, temporary password refresh, and host pause/resume.
  - Interactive Incoming Approval Banner & live per-session permission toggles (`Input`, `Clipboard`, `Audio`, `Files`).
  - High-FPS Remote Session viewer with multi-monitor switcher, screen rotation (`0°/90°/180°/270°`), Codec (`TileDelta` / `H.264`), Quality (`Best` / `Balanced` / `Low`), Scale (`Fit` / `1:1`), Audio mute, View-only mode, and live telemetry HUD (`QUIC Direct` / `WSS Relay`, FPS, RTT, kbps).
  - Dual-pane File Transfer manager with Zstd chunking, BLAKE3 resume verification, and Transfer Queue panel.
  - Native CJK IME support, Light/Dark/System themes, English & 简体中文 UI, system tray, and launch-at-login.

## Config & Logs

Stored in your platform's user configuration directory for `remote-desktop-client-rust`:
- `config.json`
- `remote-desktop-client-rust.log`

## License & Distribution

This repository hosts **public binary releases** only; the source code is private.

Distributed under the **WTFPL v2** license — see [LICENSE](./LICENSE) for details.
