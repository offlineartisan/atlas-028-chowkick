# atlas-028-chowkick

**Deep strike** · Tune the attack and resonance of a synthesized kick.

![Atlas 028 Deep strike CLAP editor with Punch, Fall, Decay and Clip controls](docs/screenshot.png)

[More in Drums and beats](https://github.com/offlineartisan/gedk-atlas#drums-and-beats) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [Chowdhury-DSP/ChowKick](https://github.com/Chowdhury-DSP/ChowKick) (BSD-3-Clause) as a real-time stereo CLAP plugin (Instrument / Synth) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Circuit-modeled vintage kick drum synthesizer

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-028-chowkick/releases) page:

- **Linux (`x86_64`)**: `atlas-028-chowkick-linux-x86_64.clap.tar.gz` — extract `atlas-028-chowkick.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-028-chowkick-macos-arm64.clap.tar.gz` — extract `atlas-028-chowkick.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=28 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_028_chowkick.so` to `atlas-028-chowkick.clap`.
On macOS, package `target/release/libatlas_028_chowkick.dylib` into `atlas-028-chowkick.clap/Contents/MacOS/atlas-028-chowkick`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
