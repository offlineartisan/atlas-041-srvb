# atlas-041-srvb

**Diffusion room** · Place early reflections around a stereo source.

![Atlas 041 Diffusion room Kiln Ceramic CLAP editor with Scale, Diffuse, Damping and Blend controls](docs/screenshot.png)

[More in Reverb and space](https://github.com/offlineartisan/gedk-atlas#reverb-and-space) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [elemaudio/srvb](https://github.com/elemaudio/srvb) (MIT) as a real-time stereo CLAP plugin (Audio Effect) with an embedded software-rendered Kiln Ceramic UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Algorithmic reverb written in JavaScript / Elementary Audio

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-041-srvb/releases) page:

- **Linux (`x86_64`)**: `atlas-041-srvb-linux-x86_64.clap.tar.gz` — extract `atlas-041-srvb.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-041-srvb-macos-arm64.clap.tar.gz` — extract `atlas-041-srvb.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Editor

The **Kiln Ceramic** panel uses GEDK’s native controls. Drag vertically to adjust a macro, hold Shift for finer changes, scroll to step, or right-click to restore its default.

## Build from Source

Use Rust 1.95+ and the [Atlas build kit](https://github.com/offlineartisan/gedk-atlas/tree/6544bfecb5038a3be0ee7e4e5ea670ba800785c5/build-kit) for the matching GEDK controls, DSP and fonts. From this checkout, run

```bash
git clone --depth 1 https://github.com/offlineartisan/gedk-atlas.git ../gedk-atlas
bash ../gedk-atlas/build-kit/build.sh .
```

The native CLAP file or Apple Silicon bundle is written to `dist/`. Mac builds are ad hoc signed.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
