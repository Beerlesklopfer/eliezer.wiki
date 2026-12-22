# Project Status

## 22.12.2026 – Word probabilities for speech recognition (pull request 28)

- `POST /v1/audio/transcriptions` with `response_format=verbose_json` accepts `timestamp_granularities[]=word` and returns `words`
  with `word`, `start`, `end` and `probability` (the lowest one of the tokens of the word). Answers without that request are unchanged.
- The tokens come from `segments[].words[]` of whisper-server v1.9.5 (docs/Runtimes.md). Tests with the fake backend and the fake
  `whisper-server`: lowest token, punctuation, a split character, several segments, a long file, no token data.
- Checked in the review with the installed `whisper-server` on the CPU (model `base`) and 97 public recordings in German, English,
  French, Japanese and Chinese: 1558 words, in every segment the same text as the segment, each with a probability. Not checked yet:
  the running service with its production model on the GPU.
- Known limits: for a character split over several tokens the program reports the probability of the first token only; the
  times are estimates (segments cut at them started about 0.45 s early, measured on the branch `fix/segment-timestamps`) and can overlap where the pieces of a long file meet. In Chinese and Japanese, which have
  no spaces, a word is practically a whole segment.

## 20.12.2026 – Releases 0.6.0 and 0.6.1 as an APT repository

- Packages per runtime: `eliezer-rocm`, `eliezer-cuda`, `eliezer-vulkan`, `eliezer-cpu`; each provides, conflicts with
  and replaces `eliezer`, so one of them replaces a package built before 0.6.0 and keeps the configuration.
- The APT repository is flat and lives in the assets of the latest GitHub release
  (`https://github.com/Beerlesklopfer/eliezer/releases/latest/download ./`). It is signed with the ForgeIEC key
  (`BEBD FEF8 F980 2EC5 8A90  B818 9A9C 9199 6BB8 8DB4`); the public key is on the website
  (`/apt/eliezer-archive-keyring.gpg`). INSTALL.MD and the website describe the installation.
- `.github/workflows/release.yml`: a tag `v*` that matches the workspace version builds cpu, vulkan and cuda on
  GitHub's ubuntu-24.04 runners and rocm on a self-hosted runner (`vars.ROCM_RUNNER`); only the publish job, in the
  environment `release` (tags `v*` and `main` only), sees the signing key. Started by hand, it builds and publishes
  nothing (trial run). Workflows from forks need approval for every external contributor.
- The CUDA package links the CUDA runtime and cuBLAS statically; it needs only the NVIDIA driver and glibc 2.39
  (Debian 13, Ubuntu 24.04).
- 0.6.0 (19.12.): cpu 6.5 MB, vulkan 9.7 MB, cuda 460 MB, no rocm (no runner yet).
- 0.6.1 (20.12.): issue 9 (409 `blocked_by_pinned_model` names the pinned model that keeps an image model off the
  GPU; a refusal counts as free only what the request may evict) and the first `eliezer-rocm`: 1.56 GB, 4.1 GiB
  unpacked, for gfx1030, gfx1100, gfx1101, gfx1102, gfx1150, gfx1151, gfx1200 and gfx1201. The image, speech
  recognition and music helpers were built for gfx1100 and this machine's CPU only; they now take the release
  architectures as a CMake list and `GGML_NATIVE=OFF`.
- Checked in a fresh debian:13 container for both releases: `apt update` without warnings, every package offered,
  `eliezer-cpu` (0.6.0) and `eliezer-rocm` (0.6.1) install and report their version. No model was loaded there (no
  GPU); vulkan and cuda were not installed.
- Build times of 0.6.1: cpu 7 min, vulkan 9 min, rocm 19 min (partly from earlier build output), cuda 61 min.
- The workstation powered off hard at 03:07 on 20.12. during the first ROCm build on all 32 threads: no shutdown,
  panic, MCE or OOM in the log. It had happened before under long all-core load (15.12., 16.12.) and once without a
  visible build (19.12.), so the hardware is the likely cause (memory overclock, CPU boost or power supply), not
  proven. The runner is limited to the second CCD (`AllowedCPUs=8-15,24-31`, 16 threads); both later ROCm builds ran
  through.

## 11.12.2026 – What the switch between GPU and CPU costs (approval pending)

- New check `tests/m6/switch-check.py`: the same prompt (temperature 0, 200 tokens) against the running service, with
  the language model alone on the GPU, on the CPU while an image is drawn, and after the image model is unloaded.
- Measured with `mistral-7b-instruct-v0.3-q4-k-m` (context 32768, no flash attention) and `flux2-klein-4b`
  (512×512, 4 steps), four runs:

  | Phase | First token | Tokens/s |
  |---|---|---|
  | GPU, warm | 0.01 s | 125 |
  | CPU, first request while the image model loads | 1.2 to 1.3 s | 10.8 to 12.5 |
  | CPU, warm | 0.08 s | 12.4 to 13.5 (once 7.2, while whisper-de loaded beside it) |
  | Back on the GPU, first request | 0.7 to 1.6 s | 125 |

  The image was drawn in 8 to 14 s beside the chat requests. The CPU is about a tenth of the GPU; each switch costs
  about one to one and a half seconds before the first token.
- Seen live: another client uses `whisper-de` regularly (it loads about every 31 minutes, and again right after an
  image model leaves the GPU). A speech model used in the last two minutes has priority on the GPU, so twice the
  language model stayed on the CPU where the check expected the GPU. The check now waits that out and reports
  `INCONCLUSIVE` instead of `FAIL` when another model on the GPU may be the reason.

## 09.12.2026 – llama.cpp v1.1.1, Qwen4 runs on the card (approval pending)

- Qwen4-35B-A3B (unsloth UD-Q4_K_M) did not load with llama.cpp of 4 November (`llama-cpp-sys-2` 0.1.160): `unknown
  pre-tokenizer type: 'qwen4'`. The reason was only visible after llama.cpp's warnings and errors went to the log
  (they were voided before). llama.cpp v1.1.1 (4 December) knows it; no llama-cpp-2 release carries it yet, so the
  crate comes from utilityai/llama-cpp-rs pull request 1207 at a fixed commit. Eliezer compiles against it unchanged.
- ROCm 7.2 cannot compile two flash attention kernels of v1.1.1 for gfx1100 (`fattn-mma-f16 … ncols1_32/64-ncols2_1`,
  "Operand has incorrect register class", at -O3 too). First bad commit: llama.cpp #32930; with it reverted both
  compile. The build scripts set `GGML_CUDA_FA=OFF` until that is fixed: no flash attention for any model (more KV
  memory and slower long contexts) – a stopgap.
- Qwen4's chat template uses `{% generation %}`, which minijinja does not know; it now renders as `{% with %}`. A
  model whose template cannot be used (it renders one user turn at load) now fails its load; before, it showed as
  loaded while every request failed.
- Open: without flash attention llama.cpp's compute buffer grows with the context (estimated about 2 GB at 32k with
  32 query heads, not measured); the calculated estimate keeps its flat 0.5 GB. Models with a long context should get
  a measured `vram_gb` until the buffer is measured on the card.
- llama-cpp-2 comes from the merge of pull request 1207 on llama-cpp-rs `main` until 0.1.162 is released.
- Measured (`cpu_moe_layers = 8`, `vram_gb = 21.0`, context 32768, no flash attention): load 5.2 s, about 21.3 GB of
  VRAM (22.9 GB used with 1.6 GB beside it), about 55 tokens/s for a 900-token answer, reasoning and answer separated,
  a tool call comes back as `tool_calls`.
- Seen live: Qwen4 placed on the CPU (the GPU was taken) used 21 GB plus its 11.5 GB n-gram table through mmap, which
  the RAM estimate does not count; with a full `/tmp` (tmpfs) the kernel's OOM killer ended programs. Until the
  estimate counts the table, the model is configured with `device = "gpu"`.

## 08.12.2026 – An idle speech model yields the GPU (approval pending)

- Seen live: `whisper-de` (2 GB, idle for minutes) was loaded, so `qwen/qwen3.8-27b` (20.5 GB) and
  `qwen/qwen3-coder-30b` were placed on the CPU. Speech, synthesis and music models counted as "image" for the
  GPU priority, and that priority held while they were merely loaded.
- New `Instance::yields_when_idle` (speech recognition, synthesis, music): such a model keeps the priority only while
  it loads, has a request in flight or one waiting. A planner test and a supervisor test (a language model evicts
  the idle speech model and lands on the GPU) pass; the diffusion tests are unchanged.
- One workspace run showed three failing tests, the next three runs none; not identified yet (flaky).

## 08.12.2026 – Expert offload (`cpu_moe_layers`), Qwen tool calls without `<tool_call>`, opencode (approval pending)

- `cpu_moe_layers = N` keeps the expert tensors of the first N layers in RAM (one llama.cpp tensor-buffer override per
  layer, pattern `blk\.I\.ffn_(up|down|gate|gate_up)_(ch|)exps` as in llama.cpp's `--n-cpu-moe`). Config validation and a
  pattern test pass; clippy and the build with `--features rocm` are clean. Not yet measured on the card: the first
  candidate, Qwen4-35B-A3B (unsloth UD-Q4_K_M, 23.7 GB without its n-gram table), is still downloading.
- opencode 2.4.6 talks to Eliezer through `@ai-sdk/openai-compatible`. With qwen3-coder-30b the tool calls came back as
  text: a recorded stream shows `<function=read>…</function></tool_call>` without the opening marker. After the parser
  fix two runs read a file through the `read` tool and answered correctly (the model ran on the CPU, because the
  loaded speech model left too little of the GPU budget).
- Found, not fixed yet: `inspect`/`get` ignore weight files in subfolders (unsloth layout); the estimate counts a
  Qwen4 n-gram table (`per_layer_token_embd`, read lazily from the file on the CPU) as GPU memory; `eliezer get` ends
  after one progress poll without an answer within 15 s although the download goes on.

## 31.10.2026 – Command line: `say`, mp3, voices with text and cut, help per command (approval pending)

- `eliezer speak` reads the text from `--file -` (standard input) as well as from `--text`, `--file FILE` and plain standard input; `say` is a
  synonym; `-o` and `--output` are other spellings of `--out`. `--format mp3` is new: the command encodes the WAV stream of the service with LAME
  (`mp3lame-encoder` 0.2.5, constant 96 kbit/s, no tag, so it works on a pipe) block by block. The new dependency is LGPL-3.0 and built from C
  sources (see `Dependencies.md`); the package still has to carry the licence text and the source offer. Checked live: a 2.5 s file, 24 kHz mono,
  read by ffprobe.
- When the service does not know the voice, the message lists the voices there are and names `--voice`; with none it says how to add one.
- `eliezer voices` has the alias `--list-voices`. `voices add` takes `--name NAME` and `--file`, given twice for the recording and a `.txt` file
  with the words spoken in it, and `--start`/`--length` (seconds, `MM:SS`, `HH:MM:SS`) to cut a part out of a long recording before the upload
  (the decoder of the service is used; no ffmpeg). Found by a real upload: a 37 MB sermon is over `voice_max_file_mb` (20) and `voice_max_seconds`
  (120), and the refusal arrived as "Broken pipe" because the service answered and closed before the body was read. The client now reads the
  answer while it sends, and the service reads and drops the rest of a refused file (up to 1 GiB) before it answers.
- `eliezer COMMAND --help` and `eliezer help COMMAND` print the help of that command only (also for commands that need arguments).
- Tests: all new options are covered against the fake service (`tests/m9/speak_cli.rs`). Known, not mine: `a_service_that_disappears_stops_the_run_after_the_current_file`
  (`tests/m4/transcribe_cli.rs`) fails in about one run in four to eight when the whole suite runs in parallel (4 of 8 runs on the commit before these
  changes); alone it passes. Cause not found (a freed port that another test takes is suspected).

## 31.10.2026 – Live checks and the package (approval pending)

- **Speech recognition, live** (Radeon RX 7900 XTX, ROCm, whisper.cpp v1.9.5 built statically with HIP by `scripts/build-whispercpp.sh`, model
  `cstr/whisper-large-v3-turbo-german-ggml` fetched by `eliezer download`): a German sermon of 53 min 48 s was transcribed in 49 to 53 s (about 60
  times real time) through the installed package and through `eliezer transcribe`. The program takes the 16 kHz mono WAV of the service.
  Finding: with `verbose_json` the program wraps segments after about 60 characters on a token boundary, which cut words in two; the service
  now sends `split_on_word` (a setting).
- **Speech synthesis, live** (audio.cpp with `AUDIOCPP_MODELS=minimax_music3,chatterbox`, model `Chatterbox-GGUF/chatterbox-q8_0.gguf`, one
  cloned voice of 26 s): the `.gguf` file is accepted as the model path; Chatterbox has **no speaker of its own** and fails without a reference
  voice (hence `requires_voice`: `400` with a hint); the audio is 24 kHz mono 16 bit; two sentences took 3.9 s, a poem of 5 min 45 s took 94 s (3.7
  times faster than real time); streamed, the first audio arrived after 0.9 s. Not measured: the memory, `seed` and `speed`, that a client that
  went away frees the GPU, playback in sox and mpv. Details in `docs/Runtimes.md`.
- **Round trip** (text to speech and back, first 10 minutes of a German sermon, 1 504 words, reference voices used only locally): word error rate
  0.8 % with a 26 s cut of a private recording and 1.9 % with a 28 s cut of the speaker's own voice from the sermon (synthesis 3.5 to 3.6 times
  faster than the audio). The differences are single words, numbers and spelling; the one insertion of 11 words in the second run most likely
  comes from the recognition of the read-back, not from the synthesis. Weakest point: digits (verse and year numbers), a step that writes numbers
  as words before the synthesis is not implemented. See `docs/Runtimes.md`.
- **Package:** `scripts/build-deb.sh rocm` bundles `sd-server`, `audiocpp_server` and `whisper-server` (the last one statically linked, with its license
  text) in `/usr/libexec/<triplet>/eliezer/`; `SKIP_SDCPP=1`, `SKIP_AUDIOCPP=1` and `SKIP_WHISPERCPP=1` leave one out and `AUDIOCPP_MODELS` sets the
  families of `audiocpp_server`. `scripts/bundle-rocm.py` keeps only the GPU kernel files of `AMDGPU_TARGETS` (the installed card; `BUNDLE_ALL_ARCHS=1`
  keeps all): for `gfx1100` the package is 1.05 GB (1.76 GB unpacked) instead of 2.99 GB (6.8 GB), which fits on a root file system with a few
  GB free (the first install of the larger package ran out of space on `/`). No model is part of the package. Turning the speech kinds on (the
  order: package, configuration, restart, `eliezer download`, `eliezer voices add`) is described in `INSTALL.MD`.
  Not yet checked: that rocBLAS and hipBLASLt find all they need with the reduced kernel files of the installed package (checked so far: the
  package contents, not a run).

## 31.10.2026 – Streaming speech synthesis, `eliezer speak` and `eliezer voices` (approval pending)

- `POST /v1/audio/speech` of a `tts` model: `"stream": true` and `response_format` `pcm` (raw 16 bit little-endian samples; rate, channels and bits
  in `X-Audio-Sample-Rate`, `X-Audio-Channels`, `X-Audio-Bits`) or `wav` (open length, sizes `0xFFFFFFFF`, for sox, ffmpeg, mpv). Chunked; the first
  passage is read before the status is sent, then sent at once; the pauses are silence in between. The rate is that of the first passage; a later
  passage with another rate or channel count ends the stream (no resampling: it would hide a misbehaving program). A client that goes away stops the
  following passages (also in the middle of one); an error after the first bytes aborts the connection without the closing chunk. Without `stream`
  nothing changed; `pcm` without `stream` is one body. mp3 and flac stay with sox/ffmpeg: no encoder in Eliezer, no new dependency.
- `eliezer speak` (text from `--text`, `--file` or stdin; audio to stdout, a regular file via `.part` and rename with the real WAV sizes, or a named
  pipe written as it is) and `eliezer voices`, `voices add NAME FILE`, `voices rm NAME`. A reader that quits (broken pipe) ends with exit 0.
- Tests (no network, no GPU): the framing over a real loopback connection (chunked, closing chunk, abort), the open WAV header, first bytes before
  the last passage, the stop after a disconnect (counted at the fake backend), rate rules; the commands against a fake service with stdout, file,
  named pipe, broken pipe, exit codes.
- Not verified: no real `audiocpp_server` was run: that dropping the request to the program frees the GPU at once, the real sample rate of the answer,
  and that sox/ffmpeg/mpv read the stream with a real model (the open WAV header is checked byte for byte only).

## 31.10.2026 – Speech synthesis with voice cloning (audio.cpp) (approval pending)

- New kind `tts` on the existing `audiocpp` backend (no new crate, no new dependency): `extra.family` (`chatterbox` default,
  `cosyvoice3`), `language`, `speed`, `default_voice`, `max_input_chars`, `max_passage_chars`, `pause_ms`, `paragraph_pause_ms` and
  `tts_options` (numbers from a list per family). `[backend.audiocpp]` gets `voices_dir` (default `voices` in the model store),
  `max_input_chars`, `max_passage_chars`, `pause_ms`, `paragraph_pause_ms`, `voice_max_file_mb`, `voice_max_seconds`,
  `voice_name_max_chars`, `voice_sample_rate`, `max_voices`. Nothing is hard-wired, no model is in the package.
- `POST /v1/audio/speech` chooses by the kind of the model (music is unchanged). A text is cut into passages at sentence boundaries
  (umlauts, quotes, numbers and initials before a full stop are handled; long sentences are cut at commas, then between words), the passages
  are read one after the other and joined with the configured pauses; the answer is one WAV file (only `wav`: no mp3/flac encoder, to avoid a
  heavy dependency). `400` unknown voice or wrong field, `404` unknown model, `413` text too long.
- Voices: `GET`/`POST /v1/audio/voices` and `DELETE /v1/audio/voices/{name}` (API key like the other modifying endpoints). Names are
  checked against the files of the directory before a path is built, uploads are decoded by `eliezer-speech` and stored as mono WAV (mode
  0600 in a 0700 directory), never overwritten without `replace=true`, never served or logged. Consent and profiles stay with the calling application.
- `scripts/build-audiocpp.sh`: the model set is `AUDIOCPP_MODELS` (default `minimax_music3`; `minimax_music3,chatterbox` for both).
- Tests (without network and GPU): configuration, passage splitting and joining, the backend against the fake `audiocpp_server`, the
  endpoints with path tricks, limits, upload/list/delete, the API key.
- Not done: no build with a speech model and no live run, so the interface is checked against the source of audio.cpp only
  (`docs/Runtimes.md`, in particular: `.gguf` as `path`, the sample rate of the answer, `seed` handling, memory, speed, German quality);
  Ming-3.0-TTS (published after the pinned commit) and XTTS v2 (not in audio.cpp) are not available; no streaming; no job API.

## 30.10.2026 – Speech recognition (whisper.cpp) (approval pending)

- New kind `stt` and backend `whispercpp`: each loaded speech model is a `whisper-server` child process of whisper.cpp (loopback
  port, cleared environment, private run directory removed on unload, `/health` check, no ffmpeg). `[backend.whispercpp]`:
  `program`, `port_range`, `library_path`, `flash_attn`, `gpu_device`, `chunk_secs`, `overlap_secs`, `max_file_mb`,
  `max_audio_minutes`, `split_on_word`, `max_segment_chars`, `load_timeout_secs`, `request_timeout_secs`, `stop_grace_secs`; per
  model `source.file` (the ggml file) and `extra` `language`, `threads`, `max_file_mb`, `max_audio_minutes`, `split_on_word`,
  `max_segment_chars`. `device = "cpu"` runs a model on the processor without the GPU slot.
- `POST /v1/audio/transcriptions` (OpenAI shape): `json`, `text`, `verbose_json`, `srt`, `vtt`; `400` not audio, `413` over the
  limits, `404` unknown model or no speech model. The service decodes MP3, M4A/AAC, Ogg Vorbis, FLAC and WAV to 16 kHz mono in Rust
  (new crates `symphonia` 0.5.5 and `rubato` 0.16.2, `eliezer-speech`), cuts long files into overlapping pieces and joins the
  segments by time. `type: "stt"` and `capabilities.transcription` in the model list.
- Tests (without network and GPU): decoding of generated WAV and one-second MP3/FLAC/Ogg/AAC fixtures, chunk plan and join,
  all formats, the error cases, the limits, the GPU slot, the config checks, and the backend against a fake `whisper-server`.
- Not done when this entry was written (the first four points were done later, see the entry "Live checks and the package" above): the real
  `whisper-server` was not built or run; no listening test; no measurement of speed or memory; no build script and no bundling of the program in
  the package. Still open: the memory of the program (`vram_gb` in the example is an estimate) and a job API for very long files (the request is
  synchronous).

## 20.10.2026 – Music models (MiniMax Music 3) and fixes (approval pending)

- New backend `eliezer-audiocpp`: each loaded music model is an `audiocpp_server` child process of audio.cpp (commit 18bba55,
  Apache-2.0, built with HIP by `scripts/build-audiocpp.sh`) with a configuration file the service writes into a private
  directory. `kind = "music"`, `[backend.audiocpp]` (`program`, `port_range`, `compute`, `library_path`), `source.file` is the
  package directory, `extra` takes `language_model`, `rvq_depth_decoder`, `flow_transformer`, `duration_sec`, `steps`, `cfg_scale`.
- `POST /v1/audio/speech`: lyrics as `input`, the description as `instructions`, `duration_sec` (1 to 300), `seed`; the answer is a
  WAV file. `capabilities.music_generation` in the model list. The model takes the GPU like an image model.
- Live on the Radeon RX 7900 XTX with `audio-cpp/MiniMax-Music3-GGUF` (Q4_0): a 20 s song in 1 min 20 s including the load, a warm 30 s
  song in 2 min 32 s, 44.1 kHz stereo. Not listened to; the samples are non-silent and vary in loudness. No leftover process
  or directory after stopping the service.
- Fix found on the way: a failed picture or song request no longer marks the model as crashed while its program still answers
  (it used to drop the model and the jobs other requests had running on it). A request the program refuses is a 400.
- `eliezer status` and `ps` list running and waiting downloads; `eliezer rm ORG/REPO` deletes a fetched repository; a command without
  its arguments prints its usage; the download progress is one line rewritten in place.
- Image editing (`POST /v1/images/edits`, `capabilities.image_edit`) and `extra.tokenizer` for MOSS-Image; `sd-server` and
  `audiocpp_server` move to `/usr/libexec/<triplet>/eliezer/` in the package.
- Not done: the package with `audiocpp_server` was not rebuilt and checked in a clean container (`tests/deb/check-package.sh` knows
  the new program); the sound quality was not judged by a person.

## 20.10.2026 – M6 image service and version 0.6.0 (approval pending)

- Version set to 0.6.0 as requested (Cargo, changelog, installation example, README). The changelog section 0.5.0 keeps
  the ROCm bundle; everything since is in 0.6.0.
- New crate `eliezer-sdcpp`: each loaded image model is an `sd-server` child process of stable-diffusion.cpp on a
  loopback port of `[backend.sdcpp] port_range`. It is started without a shell, with a cleared environment (only PATH,
  LD_LIBRARY_PATH, HOME, TMPDIR, XDG_CACHE_HOME and the device selection) and arguments built from the configuration
  (`--diffusion-model`, `--llm`, `--vae`, `--offload-to-cpu`, `--steps`, `--cfg-scale`, `--sampling-method`). Ready when
  `GET /v1/models` answers; `POST /v1/images/generations` returns PNG images. The name `sd_cpp_extra_args` is removed
  from every prompt, because the program reads native settings from such a block inside the prompt. A `RoutingBackend`
  sends models to llama.cpp or stable-diffusion.cpp. New model settings `extra.steps`, `extra.cfg_scale`,
  `extra.sampling_method`, `extra.offload_to_cpu`.
- Tests without GPU: a stand-in `fake-sd-server` (reads its behavior from the model file) covers start and stop, the
  arguments (paths with spaces and shell characters stay one argument), the cleared environment, prompt cleaning, sizes,
  errors (crash while loading, never ready, slow load, death after the first image, 500 and 400 answers), port
  selection and a full range. 8 backend tests, 206 workspace tests in all, format and Clippy (also with `rocm`) clean.
- Checked live on the Radeon RX 7900 XTX with Qwen Image 2.1 Q4_K_M (int8 encoder, bf16 VAE, 20 steps, cfg 4), through the
  service's own endpoint: a photographic fox in 13 s at 512x512, a workshop bench with calipers and a gearbox in about 80 s
  at 1024x1024, 768x512 twice in 50 s. The weights stay in RAM (idle VRAM +0.6 GB); at most +6.4 GB while drawing 1024x1024.
- GPU priority end to end: with the image model loaded, Mistral (device `auto`) was placed on the CPU (`eliezer ps`:
  DEVICE cpu, 9.2 GB of the 36 GB RAM budget) and answered in 3 s; the image model stayed on the GPU. Unloading the
  image model or stopping the service with SIGTERM leaves no `sd-server` process behind.
- The ROCm package contains `sd-server` (`scripts/build-sdcpp.sh`) in the multiarch libexec directory
  `/usr/libexec/x86_64-linux-gnu/eliezer/` (run path to the libraries, `libomp` among them, in
  `/usr/lib/x86_64-linux-gnu/eliezer/`, so no library path is required; `[backend.sdcpp] library_path` stays available for other installations).
- Open: FLUX.2 klein is downloaded (4.3 GB) but not run: it needs a text encoder and a VAE of its own. The
  asynchronous native API of the server (progress, cancel) is not used yet. The helper LLM for prompts is not built.

## 20.10.2026 – Verification of M5 and fixes found on the way

- M5 was verified against its criteria with real network access and a made-up token (details in the M5 entry below).
- A system message to Mistral 7B v0.3 answered 400 "does not fit the context window": its chat template rejects the system
  role. Now the text is put in front of the first user message for such templates (checked live in both dialects).
- A missing configuration section or field is named in the error message instead of `<configuration>`.
- The full test run (198 tests before M6) and Clippy were clean before every push.

## 19.10.2026 – apt package version 0.5.0-1

- Built target/debian/eliezer_0.5.0-1_amd64.deb with the ROCm runtime.
- Bundled 14 GPU libraries, HIP runtime compiler, rocBLAS/hipBLASLt kernels and
  license notices in /usr/lib/x86_64-linux-gnu/eliezer; the package is about 2.8 GB.
- Debian 13 supplies general/Vulkan build prerequisites, but its native HIP 5.7
  development packages do not match this ROCm 7.2 ABI. Matching AMD SDK needed to build.
- Binary reports Eliezer 0.5.0; dpkg metadata confirms version 0.5.0-1.
- Format and Clippy pass; 139 offline tests pass with an isolated home.
- Initial test run inherited saved host credentials and failed two CLI auth tests.
- Clean Debian container lifecycle passes without host ROCm mounts; no unresolved libraries.
- User installed 0.5.0-1; service health and private library resolution verified.
- Installed Mistral smoke test: load 1.53 s, inference request 0.37 s, unload 0.03 s;
  model unloaded and service healthy afterwards. Evidence: tests/deb/results/installed-0.5.0.json. M5 acquisition remains pending; Candle stays on its experiment branch.
- Evidence: tests/deb/results/package-0.5.0.json.


## 20.10.2026 – M5-01 to M5-03: downloads, pins, token (approval pending)

- `POST /api/v1/models/download`, `GET /api/v1/models/download[/{id}]`, `GET /api/v1/models/pins`, commands
  `eliezer get`, `download` and `pins`; allowlist `[huggingface] allow`; files in
  `<models_dir>/<Organisation>/<Repository>/`; resumable, SHA-256 and size checked, renamed only when they match;
  pin file per repository; deviations reported at start; `cache_limit_gb` (507); license notice (403) for gated
  repositories.
- Token from `huggingface.token_file` (a file readable by others is not used) or `HF_TOKEN`, never in arguments,
  logs or messages; `scripts/check-secrets.sh` searches logs, the journal and the process list without printing a
  match.
- Tests without network (fake hub): fetch, wrong checksum, wrong sizes, interruption and resume, a hub without
  range support, gated repository with and without token, symbolic links and `..` in names, the allowlist, the
  limit, a busy repository, the pin report with `modified`, `missing` and `size_mismatch`, the command line client,
  and the secret check against synthetic logs and process lists.
- Checked live (2026-10-20, own instance, real Hugging Face): `eliezer get leejet/FLUX.2-klein-4B-GGUF` fetched
  the 4.3 GB Q8_0 file; the first try broke off after 0.2 GB (a 15 s limit of metadata requests also applied to the
  download; fixed, with a test) and the second one continued from the partial file. SHA-256 of the file, the listing of
  Hugging Face and the pin agree (`sha256sum`, `eliezer pins --verify`). A pin with a missing file is logged at start
  (`pin_deviation`). A token file with mode 0644 is not used (warning); with 0600 and a made-up token a gated
  repository (`meta-llama/Llama-3.2-1B`) passes the local gate, Hugging Face answers 401 and the job ends with the
  license notice. Without a token the answer is 403 `license_required`. `../` in a file name is 400, a repository
  outside the allowlist 403. A cache limit of 1 MB answers 507 before anything is written. `check-secrets.sh` finds
  the made-up token neither in the logs nor in the process list.
- Not shown: a download with a valid token from a gated repository (no repository with an accepted license was at hand).

## 20.10.2026 – Image input with the llama.cpp runtime

- A model with `source.projector` (the `mmproj` file) and `vision = true` reads images: `image_url` parts as
  base64 `data:` URIs (OpenAI and Anthropic dialect). Links are refused and never fetched; at most 8 images per
  request, 20 MB each, 40 MB together. The multimodal library (`mtmd`) encodes the images and decodes the prompt
  into the slot; the other requests of that model wait meanwhile. A model without projector answers 400.
- Checked on the Radeon RX 7900 XTX with `tests/m5/vision-check.py` (a drawn page with three lines): olmOCR 2 7B
  (444 prompt tokens), Qwen3.8 27B (369) and Gemma 4 26B (174) all read back the invoice number and the total.
  Text-only requests to the same models, the refusal of links and the refusal for a model without projector pass too.
- Found on the way: the library default keeps the full context for sliding-window layers (`swa_full`). Gemma 4 at
  32 768 tokens then took 25.4 GB of VRAM; with only the window kept (as the estimate assumes) it takes 19.7 GB.
  `tests/m4/live-check.py` still passes 19 of 19 on Gemma 4 and gpt-oss (prefix reuse, parallel requests).
- Gemma 4 only created its context with a micro-batch of 512: the runtime steps down (2048, 1024, 512) and limits
  the image size to the micro-batch reached.
- Limit: when the projector needs more VRAM than is left, llama.cpp aborts the process (`GGML_ASSERT(buffer)`)
  instead of returning an error. Seen with Gemma 4 before the `swa_full` fix; keep the VRAM budget and reserve
  realistic. The memory estimate counts the projector file (`projector_gb`), not its working buffers.

## 20.10.2026 – M5-00 Hugging Face search (approval pending)

- New crate `eliezer-hub`: the interface `Hub`, the real client `HfClient` (reqwest, rustls) and the test bench
  `FakeHub`. `assess` groups the weight files (split files count together), reads the quantization from the
  file name, judges the architecture against the runtimes (`verified`, `expected`, `unsupported`, `unknown`)
  and compares the estimate with the GPU and RAM budgets.
- API: `GET /api/v1/hub/search`, `GET /api/v1/hub/models/{org}/{repo}`; commands `eliezer search` and
  `eliezer inspect`. `[huggingface] search = false` switches it off. Nothing is downloaded, no token is sent.
- Checked live against huggingface.co (search for Qwen Image 2.1; the repository
  `abenzerps/Qwen-Image-2.1-Uncensored-Quantized` shows architecture `qwen_image21`, supported by `sdcpp`).
  Interfaces recorded in `docs/Runtimes.md`.
- Tests without network: quantization names, repository names, grouping and fit, architecture mapping,
  the real client against a local one-shot server (request line, parameters, status codes, bad JSON,
  unreachable), the API with the fake hub (filters, details, validation, switched off, errors) and the
  command line client.
- Not done: M5-01 to M5-03 (pins, download, token from file).
- Support levels are a judgement from the architecture name: `expected` means a runtime lists it, not that it
  was run here.

## 19.10.2026 – Candle ROCm model probe on the experiment branch

- Enabled ROCm in candle-nn and candle-transformers as well as candle-core;
  this fixes the initial `no rocm implementation for rms-norm` failure.
- Mistral 7B Instruct v0.3 Q4_K_M: load 1,229 ms, cold 15-token prefill 5,011 ms,
  32 decode steps at 100.7 tokens/s. CPU: load 1,612 ms, prefill 1,367 ms,
  eight decode steps at 7.9 tokens/s. Same best prompt token; maximum logit
  difference 0.8642. Numerical equivalence and longer generation remain unverified.
- Real MIOpen and rocprofiler packages downloaded and extracted under the ignored
  experiment target directory after sudo required a password. Rebuild without stubs
  passed; Mistral load 1,424 ms, warm prefill 147 ms, decode 100.6 tokens/s.
  rocprofiler is not required by this crate build script, but was supplied as requested.
- Runtime libraries are installed but require `/opt/rocm/lib` on the loader path.
- Evidence: tests/runtime/candle-rocm/results/. Main, service and installed apt
  package remain unchanged; M5 0.5.0 work is pending while this experiment takes priority.

## 19.10.2026 – GitHub CI extended with container build

- New workflow `.github/workflows/container.yml` checks on every push and every
  pull request that the Docker image builds (`docker build`), without publishing it.
- Deliberately kept minimal like the existing `rust.yml`: no buildx, no caches.
- Release workflow deliberately not created (AGENTS.md forbids tags and releases).
- Contract test workflow deferred until `tests/contract/` (M3-06) exists.

## 19.10.2026 – M2 completed, version 0.2.0

- License GPL-3.0-only per the user's decision; workspace with five crates created.
- Strict configuration with line/field diagnostics and a check of the model store
  also across existing and unresolvable symlinks.
- CLI, `/healthz`, logging and orderly shutdown via SIGTERM implemented.
- SIGHUP checks a changed configuration; the running configuration is not yet
  replaced. Invalid changes are rejected without aborting the service.
- systemd unit, CI, Dockerfile, Compose storage variants and INSTALL.MD present.
- Rust 1.99.0: format, Clippy and nine automated tests green.
- Image actually built with Rust 1.88.0; both model stores persistent after container
  re-creation. Signal/HTTP and unit syntax checks successful.
- GPU container additions verified as configuration only; rootless GPU access needs
  crun, which is missing on the host. The M2 image does not contain any model backends yet.
- Complete test logs: [tests/m2/README.md](../tests/m2/README.md).

### Installation and test limits

- [INSTALL.MD](../INSTALL.MD) describes building from source, local
  installation, systemd and operation with Docker or Podman.
- Model store tested in practice as a bind mount and as a named volume:
  model and state files are preserved after the container is re-created.
- The systemd unit was syntax-checked, with the existing local program
  in a temporary copy. No system-wide installation was performed.
- The basic scaffold does not load any models yet. Inference, downloads and API authentication
  are not implemented yet; `/healthz` confirms that the service is reachable.

### Conclusion

- Debian changelog for version 0.2.0: [debian/changelog](../debian/changelog).
- Commit `c741b29`: Lege den Rust-Workspace mit strikter Konfigurationsprüfung an.
- Commit `613e8ed`: Richte Installation und persistenten Containerbetrieb für M2 ein.
- M3 not started yet; wait for approval.
- As required, this status file stays in `.gitignore`.

## 19.10.2026 – M3 largely implemented (approval and version pending)

- Committed in small steps: VRAM calculation and scheduler (`eliezer-core`), GPU measurement
  behind a trait with fallback (`eliezer-gpu`), backend trait, fake-backend and supervisor
  (`eliezer-backend`), management API, OpenAI and Anthropic interface with SSE (`eliezer-api`).
- New in this session: integration into the service program (`crates/eliezer/src/runtime.rs`):
  system clock, models and budget from the configuration, key file (must be 0600),
  idle tick (`tick` per second), orderly shutdown. Until M4 the backend is a
  placeholder that rejects loading with 502 "Backend has failed".
- GPU measurement in the status: vendor detected automatically via `device/vendor`, method `sysfs`.
  Live on the RX 7900 XTX: total 25 753 026 560 B, used 23 026 249 728 B – identical to
  `/sys/class/drm/card0/device/mem_info_vram_*`.
- Contract test `tests/contract/models.rs` with a real LM Studio response
  (`tests/contract/lmstudio_models.json`, 7 models); the same checks for Eliezer.
  Finding: LM Studio returns `null` (e.g. `params_string` for embedding models) and calls
  reasoning levels `off`/`on`, Eliezer per the specification `none` – MultiGPT must map both.
- Format, Clippy (`-D warnings`) and all tests green, without network and without GPU.

### Gaps closed after the first M3 report

- Workspace version is 0.3.0, matching `debian/changelog`.
- NVML measurement (`nvml-wrapper` 0.13.0, loaded dynamically; without the NVIDIA driver it
  reports "unavailable" and the fallback chain continues). Auto for NVIDIA is NVML, then `nvidia-smi`.
- New endpoints `POST /v1/completions` (also streaming), `/v1/embeddings`, `/v1/images/generations`;
  the backend trait has `embed` and `image` (fake backend answers deterministically).
- `/api/v1/status` now reports `last_used_ms_ago`, `queue_len` and the queue with `waiting_secs`.
- SIGHUP applies a changed configuration and key file: models added or removed, scheduler and
  budget settings replaced, removed models refuse requests and unload when idle. Listen address
  changes need a restart (logged as `restart_required`). Invalid files are rejected, state is kept.
- Tests added: all documented cases over HTTP (insufficient memory, eviction, pinning, idle with
  test clock, wait timeout 503/529, crash 502 and reload, reasoning options, usage block, Anthropic
  events against an expectation file), client disconnect leaves the queue, chat and image take
  turns, reconfigure, end-to-end SIGHUP with the real binary, GPU probe failures (timeout, exit
  code, garbage output), vendor detection, duplicate keys. Flaky "text file busy" in the script tests fixed.
- `#[ignore]` hardware tests: `real_sysfs_amd` passes on the RX 7900 XTX (25 753 026 560 B total);
  `real_nvml_values` needs an NVIDIA card and fails here by design.
- 55 tests pass, 2 ignored; format and clippy (`-D warnings`) clean; 8 repeated workspace runs stable.

### Not possible yet

- NVML has never run against a real NVIDIA driver (no NVIDIA card on this machine).
- The `#[ignore]` real-GPU test for switching between a chat model and an image model, and any
  real inference, need the runtimes of M4 and M6. The switching logic itself is tested with the fake backend.
- A hanging `nvidia-smi`/`rocm-smi` is tested against scripts only (neither tool is installed here).
