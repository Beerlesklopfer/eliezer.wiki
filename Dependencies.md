# Dependency Decisions

The overview of tools, runtimes, GPU requirements and access permissions
is in the [project wiki](wiki/Dependencies.md).

Concrete crate versions and additional dependencies have not been decided yet.
When they are adopted, version, purpose and rationale are documented here.

## Reviewed mistral.rs upstream

The commit retrieved directly,
[`465191d0b0a7e2432d327b0de06204ab3f94d3a2`](https://github.com/EricLBuehler/mistral.rs/commit/465191d0b0a7e2432d327b0de06204ab3f94d3a2),
carries workspace version **0.9.5** and requires **Rust 1.94**.
The latest published GitHub release is
[0.9.5](https://github.com/EricLBuehler/mistral.rs/releases/tag/v0.9.5)
of 19.10.2026; its Git tag points to the same commit.
A dependency on this release has not been fixed yet.
The minimum version 1.88 from the Eliezer requirements is not sufficient for this upstream;
this difference must be decided before adoption.

## Probe dependency for AMD

`llama-cpp-2 = 0.1.160` with feature `rocm` was chosen for the isolated M1 probe:
It offers the required embedded access to llama.cpp and
supports the existing AMD card via HIP. The transitive `llama-cpp-sys-2`
compiles C++ code; CMake, a C/C++ compiler and ROCm development libraries are
build prerequisites. The probe has its own `Cargo.lock` under `tests/`.
There is no corresponding dependency in a production workspace yet.

Integration decision and limits: [M1 result](../tests/m1/README.md).

## M2 – Program frame and configuration

| Crate | Pinned version | Rationale |
|---|---|---|
| `serde` | 1.0.229 | Typed, strictly checked configuration |
| `toml` | 0.9.8 | TOML parser with error positions; compatible with Rust 1.88 |
| `serde_path_to_error` | 0.1.20 | Field paths for type errors, without copying configuration values into messages |
| `tokio` | 1.53.3 | Asynchronous HTTP program frame, signals and orderly shutdown |
| `axum` | 0.8.9 | Intended HTTP server; initially only `/healthz` |
| `tracing` | 0.1.44 | Structured operational events |
| `tracing-subscriber` | 0.3.23 | Output of the events to stdout/journald |

The concrete versions and transitive dependencies are in `Cargo.lock`.
The CLI parser and the filesystem resolution need no additional crates.
`reqwest`, GPU bindings and model runtimes are added only when they are
actually used in later milestones.
The product license is **GPL-3.0-only**, per the user's decision.

## M3 – NVML measurement

| Crate | Pinned version | Rationale |
|---|---|---|
| `nvml-wrapper` | 0.13.0 | Measures VRAM through NVML (specification 6a) without starting `nvidia-smi` for every query: no process spawn, no text parsing, exact byte values. The library `libnvidia-ml` is loaded dynamically at runtime, so the binary builds and runs without the NVIDIA driver (the probe then reports `Unavailable` and the fallback chain continues with `nvidia-smi`). Pulls in `nvml-wrapper-sys`, `libloading`, `bitflags`, `thiserror` and `static_assertions`. Licence: MIT OR Apache-2.0. Declared `rust-version` 1.60, compatible with 1.88. |

## M4 – llama.cpp runtime: chat templates

| Crate | Pinned version | Rationale |
|---|---|---|
| `minijinja` | 2.24.0 | Renders the Jinja chat template stored in the GGUF (llama.cpp's Rust binding offers only a basic template without tools). A pure-Rust engine with few dependencies (`serde`, `memo-map`; with `json` also `serde_json`, with `preserve_order` also `indexmap`), no C code and no Python. Features: `json` (the `tojson` filter, replaced by our own variant with Python spacing and no HTML escaping), `loop_controls`, `preserve_order` (keeps the order of tool parameters as in the request, which the models saw in training). Licence: Apache-2.0. Declared `rust-version` 1.70, compatible with 1.88. Version 3.0.x was released less than two weeks before the decision, so the latest older stable release 2.24.0 was chosen. |
| `minijinja-contrib` | 2.24.0 | Feature `pycompat`: Python string, dict and list methods (`startswith`, `strip`, `split`, `items`, `get`, ...) that Hugging Face templates call. Same author and release train as `minijinja`, no further dependencies. Licence: Apache-2.0. Declared `rust-version` 1.70. |

`serde` (already a workspace dependency) is used for the `tojson` serializer; `serde_json` gets the
feature `preserve_order` in `eliezer-llamacpp` (pulls in `indexmap`, MIT OR Apache-2.0), so that JSON
objects keep their insertion order when they are rendered into prompts. `strftime_now` is
implemented with `std` only (UTC), so no date crate is needed.

## Bundled ROCm Debian package

Use `scripts/build-deb.sh rocm` for the final distribution package. The helper
bundles the native shared-library closure plus HIP runtime compiler and GPU kernel
assets under `/usr/lib/<multiarch-triplet>/eliezer/`, and preserves license notices.
Standard system libraries remain apt dependencies. Kernel drivers are not bundled.

Debian 13 provides the general C/C++, CMake, Ninja and Clang build tools and
Vulkan headers/compiler. Its native HIP 5.7 / rocBLAS 5.5 development stack does
not satisfy the current ROCm 7.2 binary ABI; matching AMD development libraries
are required on the build host. No Debian-only ROCm rebuild is claimed.
The exact apt package candidates are recorded under `tests/deb/results/`.

## M5 – Hugging Face search

| Crate | Pinned version | Rationale |
|---|---|---|
| `reqwest` | 0.12.28 | HTTPS client for the public Hugging Face metadata API (`eliezer-hub`). Default features off, only `rustls-tls`: no OpenSSL. It is the client the project instructions name for outgoing requests. The command line client keeps its own small HTTP code because it only talks to the local service. Version 0.12.28 is the last release of the 0.12 line; the newer 0.13 line was not needed. |
| `axum` feature `query` | 0.8.9 | Reads the query string of `/api/v1/hub/search` into a map (adds `serde_urlencoded`). |

| `sha2` | 0.10 | SHA-256 of downloaded model files (`eliezer-hub`), compared with the hash Hugging Face lists, and of pinned files on `eliezer pins --verify`. Pure Rust, no further dependencies of note. |
| `base64` | 0.22 | Decodes the base64 images of chat requests (`eliezer-llamacpp`); already in the dependency tree through `reqwest`. `std` feature only. |
| `llama-cpp-2` feature `mtmd` | 0.1.160 | llama.cpp's multimodal library: encodes images with the vision projector (`mmproj` file) and decodes them into the context. Part of the `engine` feature. |
| `llama-cpp-2` (git) | 0.1.162, commit `b48b08f`, mirrored on the branch `pin/llama-cpp-1.1.1-b48b08f` of Beerlesklopfer/llama-cpp-rs | Pull request 1207 of llama-cpp-rs (from a contributor's fork, not yet reviewed upstream; the build compiles its `build.rs` and C++ code: a trust decision taken for Qwen4), which moves to llama.cpp v1.1.1: the first llama.cpp that loads Qwen4 (pre-tokenizer `qwen4`). A git dependency until a release on crates.io carries it; then back to a version number. Same crate, no new transitive dependencies. Built with `GGML_CUDA_FA=OFF` on ROCm 7.2 (llama.cpp issue #34167). |

| `axum` feature `multipart` | 0.8.9 | Reads the `multipart/form-data` request of `/v1/images/edits` (adds `multer` 3.1.0). Without it the service would have to parse the form itself, which is error-prone for binary files. |

The search sends no token and no key. Answers are limited to 8 MB and the whole request to 15 s.

## M8 – Speech recognition: decoding and resampling of uploaded audio

Speech recognition runs in `whisper-server` (whisper.cpp) as a child process, like every other backend; the service decodes
the upload itself, in Rust, instead of switching on the program's `--convert` (which starts ffmpeg on hostile input). Both crates
are used only by `eliezer-speech`. Pure Rust, no C code, no system library, no build tool.

| Crate | Pinned version | Rationale |
|---|---|---|
| `symphonia` | 0.5.5 | Decodes MP3, AAC in MP4/M4A, Ogg Vorbis, FLAC and WAV/PCM from memory. Default features off; enabled: `mp3`, `isomp4`, `aac`, `ogg`, `vorbis`, `flac`, `wav`, `pcm` (the formats a sermon library has; no ALAC, no MKV, no ADPCM). No C dependency (the crates may contain `unsafe` inside their codecs; the project's own code does not). Pulls in `symphonia-core`, the codec and format crates, `symphonia-metadata`, `symphonia-utils-xiph`, `lazy_static`, `log`, `arrayvec`, `bitflags` 1.3, `encoding_rs` and `bytemuck`. Licence: MPL-2.0 (file-level copyleft, compatible with GPL-3.0-only; unmodified use needs no source offer beyond naming). Declared `rust-version` 1.53. Version 0.5.5 is the last release of the 0.5 line; 0.6.1 (27.10.2026) was released less than two weeks before the decision and has a changed API, so the stable 0.5.5 was chosen, as for `minijinja`. |
| `mp3lame-encoder` | 0.2.5 | Encodes the WAV stream of `eliezer speak --format mp3` to MP3 (constant 96 kbit/s, one or two channels), block by block, so the first bytes leave while the text is still being read. Pulls in `mp3lame-sys` 0.1.11, which builds the bundled LAME 3.100 sources with their configure script, so building needs `make` and a C/C++ compiler (the container build installs `make` and `g++`; no system library is needed at run time, no tool such as ffmpeg or sox). **Licence: LGPL-3.0** (LAME and both crates), linked statically into the `eliezer` binary: the package must carry the licence text and the source offer; to be checked before a release. Alternatives looked at: running ffmpeg/sox (a run-time tool dependency), the pure Rust `rusty_mp3` (young, not probed). |
| `rubato` | 0.16.2 | Resamples to the 16 kHz the speech model needs (`FftFixedIn`, fixed ratio, synchronous FFT resampler, streaming block by block, so a long file is never resampled in one piece). Pure Rust; pulls in `realfft`, `rustfft`, `num-complex`, `num-integer`, `num-traits`, `primal-check`, `strength_reduce`, `transpose` and `log`. Licence: MIT. Declared `rust-version` 1.61. Hand-written resampling was rejected: a naive decimation without a low-pass filter makes aliasing that hurts recognition. |

Both are pinned with `=` in the workspace `Cargo.toml`. `reqwest` needs no new feature: the multipart body for the program is
written by hand (about 15 lines, text fields and one file with a boundary that is checked against the fields) instead of enabling
the `multipart` feature of `reqwest`, which would add more crates. The new crates `eliezer-whispercpp` and `eliezer-speech`
of the workspace use only the crates above and the ones already in the tree. The fixtures for the decoding tests are four one-second
sine tones (4 to 21 kB each, `tests/fixtures/stt/`), made with ffmpeg once; ffmpeg is not needed to run the tests.


## Stall timeout: tests on a paused clock

| Crate | Pinned version | Rationale |
|---|---|---|
| `tokio` feature `test-util` (dev-dependency of `eliezer-api`) | as the workspace | The stall tests run on tokio's paused clock (`start_paused`), so a 900 s timeout is tested without waiting. Only in tests; no new crate. |

`eliezer-backend` uses `tracing` (already a workspace dependency) for the `ram_short` warning.
