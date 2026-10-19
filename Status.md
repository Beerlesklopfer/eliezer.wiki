# Project Status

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
