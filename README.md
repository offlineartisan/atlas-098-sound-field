# atlas-098-sound-field

**Field trace** · Move a source around the stereo field.

![Atlas 098 Field trace CLAP editor with Spread, Range, Doppler and Air controls](docs/screenshot.png)

[More in Modulation and pitch](https://github.com/offlineartisan/gedk-atlas#modulation-and-pitch) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [mbarzach/Sound-Field](https://github.com/mbarzach/Sound-Field) (MIT) as a real-time stereo CLAP plugin (Sampler / MIDI / Utility) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — React + Three.js + GLSL audio-reactive 3D visualizer

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-098-sound-field/releases) page:

- **Linux (`x86_64`)**: `atlas-098-sound-field-linux-x86_64.clap.tar.gz` — extract `atlas-098-sound-field.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-098-sound-field-macos-arm64.clap.tar.gz` — extract `atlas-098-sound-field.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=98 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_098_sound_field.so` to `atlas-098-sound-field.clap`.
On macOS, package `target/release/libatlas_098_sound_field.dylib` into `atlas-098-sound-field.clap/Contents/MacOS/atlas-098-sound-field`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
