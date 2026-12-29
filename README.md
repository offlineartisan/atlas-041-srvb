# atlas-041-srvb

**Diffusion room** · Place early reflections around a stereo source.

![Atlas 041 Diffusion room CLAP editor with Scale, Diffuse, Damping and Blend controls](docs/screenshot.png)

[More in Reverb and space](https://github.com/offlineartisan/gedk-atlas#reverb-and-space) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [elemaudio/srvb](https://github.com/elemaudio/srvb) (MIT) as a real-time stereo CLAP plugin (Audio Effect) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Algorithmic reverb written in JavaScript / Elementary Audio

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-041-srvb/releases) page:

- **Linux (`x86_64`)**: `atlas-041-srvb-linux-x86_64.clap.tar.gz` — extract `atlas-041-srvb.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-041-srvb-macos-arm64.clap.tar.gz` — extract `atlas-041-srvb.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=41 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_041_srvb.so` to `atlas-041-srvb.clap`.
On macOS, package `target/release/libatlas_041_srvb.dylib` into `atlas-041-srvb.clap/Contents/MacOS/atlas-041-srvb`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
