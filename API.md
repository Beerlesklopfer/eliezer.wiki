# API description

Eliezer is a drop-in replacement for LM Studio: with only the base URL changed, clients that speak the
OpenAI or the Anthropic dialect (such as MultiGPT) work unchanged. This page lists every endpoint. The
authoritative specification is [Specification.md](../Specification.md) (sections 5, 6, 7 and 9.1).

- **Base URL:** `http://<host>:1234` (`server.listen`).
- **Format:** JSON bodies, UTF-8. Streaming answers use Server-Sent Events.
- **Identification:** every response carries `Server: eliezer/<version>`. The command line client uses it to
  tell Eliezer from other programs on the same port.

## Authentication

If `server.api_keys_file` is set, every path except `/healthz` needs a key:

```
Authorization: Bearer sk-…
```

The Anthropic endpoints also accept `x-api-key: sk-…`. Without a configured key file the API is open.

| Case | Answer |
|---|---|
| Key missing or wrong | `401`, `{"error": {"message": …, "type": "authentication_error", "code": "invalid_api_key"}}`, header `WWW-Authenticate: Bearer` |

Keys are made with `eliezer --new-key` (see `--list-keys`, `--revoke-key`). The message never repeats the
key that was sent.

## Errors

Every error has the form `{"error": {"message": "<English text>", "type": "<code>"}}`; the Anthropic
endpoints use `{"type": "error", "error": {"type": …, "message": …}}`. Messages never contain keys, tokens or
paths outside the configuration.

| Status | `type` | Meaning |
|---|---|---|
| 400 | `invalid_request` | Parameters are wrong, or the request does not fit the model's context window |
| 401 | `authentication_error` | Key missing or wrong |
| 403 | `hub_disabled` | The Hugging Face search is switched off |
| 404 | `not_found` | The model is not on the allowlist (or the repository was not found) |
| 409 | `insufficient_memory` | Not enough memory even after permitted eviction; the text says how much is needed and free, and names `[cpu] ram_budget_gb` when the CPU pool was meant |
| 409 | `busy` | The model is still in use (unload), or a download of this repository is waiting |
| 507 | `insufficient_storage` | A download would exceed the cache limit |
| 502 | `backend_error` | The runtime failed; the next request reloads the model |
| 502 | `model_file` | The model file cannot be read (moved or deleted) |
| 502 | `hub_unreachable`, `hub_bad_response` | Hugging Face cannot be reached or answered unexpectedly |
| 503 (OpenAI), 529 (Anthropic) | `overloaded` | The queue is full or the wait time was exceeded |

## Service

### `GET /healthz`

No authentication. `200 ok` while the service runs. (Use the path exactly as written, without a trailing slash.)

### `GET /api/v1/status`

The state of the GPU, the CPU pool, every model and the queue.

```json
{
  "gpu": {"probe": "sysfs", "total_bytes": 25753026560, "used_bytes": 1300000000,
          "free_bytes": 24400000000, "budget_bytes": 24000000000},
  "cpu": {"budget_bytes": 36000000000, "used_bytes": 0},
  "models": [{"key": "qwen3-coder-30b-a3b-instruct-q4-k-m", "state": "loaded", "device": "gpu",
              "vram_bytes": 22300000000, "last_used_ms_ago": 1200, "in_flight": 0, "queue_len": 0}],
  "queue": [{"model": "…", "waiting_secs": 1.5}]
}
```

`state` is `unloaded`, `loading`, `loaded`, `unloading` or `failed`. `device` is `gpu` or `cpu`, the pool the model
was placed in. `vram_bytes` is the memory of the instance in that pool.

## Models

### `GET /v1/models`

OpenAI form: `{"object": "list", "data": [{"id": "<key>", "object": "model", "owned_by": "eliezer", "created": 0}]}`.
With the header `anthropic-version` the Anthropic form `{"data": [{"type": "model", "id", "display_name",
"created_at"}], "has_more": false}` is returned.

### `GET /api/v1/models`

The management list in the form of LM Studio 0.4: for each configured model `type` (`llm`, `embedding`,
`image`), `key`, `display_name`, `max_context_length`, `size_bytes`, `capabilities` and `loaded_instances` (`id`,
`config.context_length`, `config.parallel`). Fields that are not known are left out.

`capabilities`: `vision` (reads images), `ocr` (`true` only for text recognition models, set with `ocr = true` in the
configuration), `tool_use` (on every model: `true` for a language model that takes `tools` in `/v1/chat/completions` and
`/v1/messages`; a llama.cpp model reports what its chat template says, as LM Studio does: it refers to `tools`;
`tool_use = true|false` in the configuration wins; `false` for embedding, text recognition, image, music and speech
models), `image_generation` (`true` only for image models), `image_edit` (`true` for image models with `extra.image_edit = true`), `music_generation` (`true` only for music models), `speech_synthesis` and `voice_cloning` (`true` only for speech synthesis models, `type: "tts"`), `transcription` (`true` only for speech recognition models, `type: "stt"`) and `reasoning` with `allowed_options` and `default`
when the model has reasoning options. An image model has no `max_context_length` and no context in its instances;
`size_bytes` is `size_gb` or the size of the files (an image model counts its text encoder and VAE too).

### `POST /api/v1/models/load`

```json
{"model": "<key>", "context_length": 32768, "parallel": 1, "device": "auto", "echo_load_config": true}
```

Only `model` is required. `device` is `auto`, `gpu` or `cpu` and overrides the model's setting for this load.
The call returns when the model is ready:
`{"type": "llm", "instance_id": "<key>", "load_time_seconds": 12.3, "status": "loaded",
"load_config": {"context_length": 32768, "parallel": 1}}`.
A different context length reloads a model that is already loaded. There is no TTL in the body: Eliezer unloads
idle models itself (`idle_unload_secs`).

### `POST /api/v1/models/unload`

`{"instance_id": "<key>"}` → `{"instance_id": "<key>"}`. A running request is awaited (up to
`request_timeout_secs`), then `409 busy`.

### `POST /api/v1/models/estimate`

The memory Eliezer calculates for a load. The body is the same as for load (`model`, optional `context_length`,
`parallel`, `device`).

```json
{
  "model": "qwen3-coder-30b-a3b-instruct-q4-k-m", "context_length": 32768, "parallel": 1, "device": "auto",
  "estimate": {"total_bytes": 22321225472, "basis": "calculated", "weights_bytes": 18600000000,
               "kv_cache_bytes": 3221225472, "overhead_bytes": 500000000, "vision_bytes": 0, "host_bytes": 0},
  "pools": {
    "gpu": {"budget_bytes": 22000000000, "free_bytes": 22000000000, "free_after_eviction_bytes": 22000000000,
            "needed_bytes": 22321225472, "fits_budget": false, "fits_now": false, "fits_after_eviction": false, "max_context_length": 29500},
    "cpu": {"budget_bytes": 36000000000, "…": "…"}
  }
}
```

(The figures are an example.) `basis` is `calculated` (weights, architecture and context), `configured`
(`vram_gb` of the model) or `measured`. `host_bytes` is the system memory a llamacpp model needs beside its GPU share
(expert offload, later parts of a split model); `needed_bytes` is what the pool has to hold: `total_bytes` on the GPU,
`total_bytes + host_bytes` on the CPU. On the GPU the `fits_*` flags also require the share to fit the RAM budget. The
CPU pool counts the RAM that GPU models hold beside the GPU. `pools.cpu` appears only when a RAM budget is set.
`max_context_length` is the largest context that fits the pool's budget, or `null` when none does. Clients should
use this endpoint instead of estimating from the file size.

## Chat and text

### `POST /v1/chat/completions`

OpenAI-compatible. `model` selects the model by key; a model that is not loaded is started and the request waits
in the queue. Supported: `messages`, `stream` (SSE, forwarded as it is produced), `stream_options.include_usage`,
`temperature`, `top_p`, `max_tokens`, `stop`, `tools`, `tool_choice`, `response_format` (JSON schema),
image parts (below) and
`reasoning_effort` (`none`, `minimal`, `low`, `medium`, `high`, `xhigh`). A value that is not in the model's
`reasoning.options` is answered with 400; without the field the model's default applies. The last chunk of a
stream carries `usage`, and Eliezer adds `"eliezer": {"ttft_ms", "gen_ms", "tokens"}` for cross-checks.

#### Images

A model with `capabilities.vision` (`eliezer ls` lists it) reads images: a content part
`{"type": "image_url", "image_url": {"url": "data:image/png;base64,…"}}` next to the text parts. The Anthropic
`image` block and `input_image` work too. Only base64 `data:` URIs are accepted; a link is refused with `400`
and never fetched. At most 8 images per request, 20 MB each and 40 MB together. A model without a vision
projector answers `400` "Model does not support image input". Reading an image takes a moment during which the
other requests to the same model wait.

### `POST /v1/completions`

Text completion with a `prompt`; also streaming.

### `POST /v1/embeddings`

`{"model": "<embedding key>", "input": "text" | ["text", …]}`. The model must have `kind = "embedding"`.

### `POST /v1/messages` and `POST /v1/messages/count_tokens`

Anthropic Messages API on the same models and queue. Requests are translated to the OpenAI form and the answers
back, including streaming events (`message_start`, `content_block_delta`, `message_delta`, `message_stop`).
`max_tokens` is required; `thinking` maps to the model's reasoning levels. `count_tokens` answers
`{"input_tokens": N}`; a counted estimate is flagged with the header `x-eliezer-estimate: true`.
Document blocks, citations and server-side tools are refused with 400.

### `POST /v1/images/generations`

OpenAI form for models with `kind = "image"`: `prompt` (required), `n` (1 to 4), `size` (`WIDTHxHEIGHT`, each 64 to
2048), `enhance_prompt` (optional; see the prompt helper below), `seed` (a whole number, optional: without it every request draws a new picture, with it the same prompt, size and
seed give the same picture) and `response_format = "b64_json"`. Answer `{"created": <unix>, "data": [{"b64_json": "<PNG>"}]}`. `model` can be
left out when exactly one image model is configured. The model is started on the first request (a child process of
stable-diffusion.cpp), takes the GPU while it is loaded and unloads after the idle time; language models use the CPU
meanwhile (see `[cpu]`). Measured on a Radeon RX 7900 XTX with Qwen Image 2.1 Q4_K_M (20 steps): 13 s for 512x512, about
80 s for 1024x1024. The prompt cannot carry settings of the program: `sd_cpp_extra_args` is removed from it.

**Prompt helper.** If the image model has `extra.prompt_helper` (a configured language model), the short prompt is first
written out as a detailed English description by that model, on the CPU, and the picture is drawn from the description.
That is the default; `"enhance_prompt": false` draws the prompt as it is, `true` for a model without helper is `400`. The
answer then has `"prompt_enhanced": true` and `data[].revised_prompt` with the text that was used; when the helper fails, the
original prompt is drawn and `prompt_enhanced` is `false`. `prompt_helper` says why: `used`, `off` (`enhance_prompt: false`),
`failed` (the helper could not answer) or `declined` (it answered with a refusal, a question or a talk instead of a description:
language models sometimes refuse a motive; the refusal is never used as a prompt). The first request also loads the helper (about a minute on the CPU).

### `POST /v1/images/edits`

OpenAI form (`multipart/form-data`) for image models with `extra.image_edit = true`; the model list reports them with
`capabilities.image_edit`. Fields: `model`, `prompt` (required), `image[]` (or `image`; one to four PNG, JPEG or WebP
files, each at most 20 MB, recognized by their first bytes), `n` (1 to 4), `size` (`WIDTHxHEIGHT`) and `seed`.
`quality`, `background`, `output_format` and other fields are accepted and ignored; the pictures come back as PNG. A
`mask` is refused. `model` can be left out when exactly one model edits pictures. The answer is that of
`/v1/images/generations` without the prompt helper fields: `{"created": <unix>, "data": [{"b64_json": "<PNG>"}]}`.
`400 invalid_request` for a model that does not edit, a missing prompt or picture, more than four pictures, a file that
is not a picture or a request that is not multipart; `404` for an unknown model; `413 payload_too_large` for a picture over
20 MB. Measured with FLUX.2 klein 4B (4 steps) on a Radeon RX 7900 XTX: a 1024x1024 picture edited in 27 s
(first request, including the load). The prompt cannot carry settings of the program, as for new pictures.

### `POST /v1/audio/speech`

Music for models with `kind = "music"` (MiniMax Music 3 through audio.cpp); the model list reports them with `type: "music"` and
`capabilities.music_generation`. The shape is that of the speech API of the model's serving framework: JSON with

| Field | Meaning |
|---|---|
| `model` | The model key; can be left out when exactly one music model is configured |
| `input` | The lyrics (required), at most 20000 characters; section tags such as `[verse]`, `[chorus]`, `[bridge]` and `[outro]` go on their own lines |
| `instructions` | The description of the music (required): genre, BPM, key, mood, vocals, instruments, arrangement |
| `duration_sec` | The length budget in seconds, 1 to 300 (default: `extra.duration_sec` of the model, else 30); the song can end earlier |
| `seed` | A whole number; without it every request composes a new song |
| `response_format` | `wav` (the only one) |

The answer is the WAV file (`Content-Type: audio/wav`, 16 bit, stereo, 44.1 kHz as measured). `400 invalid_request` for a missing or wrong field,
a model that makes no music or a body that is not JSON; `404` for an unknown model. A song takes minutes (see the measurements in
`docs/Runtimes.md`), so give the client a long timeout. The model takes the GPU like an image model: a request for it waits while
another picture or song is being made, and language models then run on the CPU.

```bash
curl http://127.0.0.1:1234/v1/audio/speech -H "Authorization: Bearer $KEY" -H 'Content-Type: application/json' \
  -d '{"model": "music3", "input": "[verse]\nMorning light through the pine\n[chorus]\nSoftly the world begins to breathe",
       "instructions": "A warm acoustic pop song, intimate female vocals, fingerpicked guitar, soft piano", "duration_sec": 30}' \
  --output song.wav
```

#### Reading aloud (models with `kind = "tts"`)

The same endpoint chooses by the kind of the model (`type: "tts"`, `capabilities.speech_synthesis`). JSON:

| Field | Meaning |
|---|---|
| `model` | The model key; can be left out when exactly one music or speech synthesis model is configured |
| `input` | The text to read (required), at most `max_input_chars` of the configuration (default 100000, `extra.max_input_chars` per model); longer is `413` |
| `voice` | A name from `GET /v1/audio/voices`; empty or missing: `extra.default_voice` of the model, else the model's own speaker. A name that is not in the list (or is not a plain name) is `400`. A model with `extra.requires_voice = true` (Chatterbox) and no voice at all is `400` too, before anything is read, with the message `The model "KEY" needs a voice: pass "voice" (see GET /v1/audio/voices) or set extra.default_voice in the model's configuration.` (plus a hint to add a voice when there are none) |
| `response_format` | `wav` (default) or `pcm` (raw signed 16 bit little-endian samples, `audio/pcm`). The service has no mp3 or flac encoder; `eliezer speak --format mp3` encodes the WAV stream in the command, sox or ffmpeg make other formats |
| `stream` | `true` sends the audio while it is read (chunked, see below); default `false` |
| `speed` | 0.25 to 4; the family must support it (Chatterbox probably does not, see Runtimes) |
| `language` | A language code such as `de` (default: `extra.language` of the model) |
| `seed` | A whole number from 0 to 4294967295 |

The text is cut into passages of at most `max_passage_chars` (default 400) at sentence boundaries; blank lines separate paragraphs. The
passages are read one after the other and the audio is joined with `pause_ms` (default 400) between passages and `paragraph_pause_ms`
(default 800) after a paragraph, so a chapter can be sent in one request (it takes as long as the reading does; give the client a long
timeout). The answer is one WAV file (`audio/wav`, 16 bit, mono; the sample rate is the model's). `400` for a wrong field, an unknown
voice or a model that is neither music nor speech synthesis, `404` for an unknown model, `413` for a text over the limit, `502` when the
program fails on a passage (the request fails as a whole).

**Streaming.** With `"stream": true` the answer is chunked (`Transfer-Encoding: chunked`) and the first passage goes out as soon as it is read,
so `sox`, `ffmpeg`, `mpv` or `play` can start while the chapter is still being read. `pcm` is the raw samples; the format is in the headers
`X-Audio-Sample-Rate` (taken from the first passage's WAV, not assumed), `X-Audio-Channels` and `X-Audio-Bits` (`16`). `wav` has an open length
(RIFF and data size `0xFFFFFFFF`), which those programs read until the end of the stream. `pcm` without `stream` is one body with a `Content-Length`.
The pauses are silence between the passages. An error in the first passage is an ordinary error answer. An error in a later passage cannot be
reported (the status is sent): the service logs it and aborts the connection without the closing chunk, so the client sees a failed transfer
(curl: error 18) and not a complete file; a passage with another sample rate than the first one is such an error. A client that disconnects
stops the synthesis of the passages that follow.

```bash
curl -N http://127.0.0.1:1234/v1/audio/speech -H "Authorization: Bearer $KEY" -H 'Content-Type: application/json' \
  -d '{"model": "reader-de", "input": "Es war einmal ein Hase.", "voice": "mama", "stream": true}' | play -t wav -
eliezer speak --voice mama --file kapitel.txt --format mp3 -o kapitel.mp3      # the same with the command line client, as mp3
```

```bash
curl http://127.0.0.1:1234/v1/audio/speech -H "Authorization: Bearer $KEY" -H 'Content-Type: application/json' \
  -d '{"model": "reader-de", "input": "Es war einmal ein Hase.\n\nEr lief über die Wiese.", "voice": "mama"}' --output reading.wav
```

### `/v1/audio/voices`

The voices that speech synthesis models clone. A voice is a file of the voice directory (`backend.audiocpp.voices_dir`, mode 0700): the
reference recording is **private** and is never served, listed with a path or logged. The service only executes; **consent and profiles are
the business of the calling application**, which decides who may have a voice and tells Eliezer only the name. All three need the API key
like the other modifying endpoints.

- `GET /v1/audio/voices` answers `{"voices": ["mama", "papa"]}`: the names, nothing else.
- `POST /v1/audio/voices` is `multipart/form-data`: `name` (letters and digits of ASCII, `-` and `_`, at most `voice_name_max_chars`, default
  64), `file` (any audio the service decodes: MP3, M4A/AAC, Ogg, FLAC, WAV; at most `voice_max_file_mb` and `voice_max_seconds`, default 20
  MB and 120 s), optional `transcript` (the words spoken in the sample, at most 8 KB; stored as `<name>.txt`; some models need it) and
  optional `replace=true`. The sample is decoded and stored as mono 16 bit WAV at `voice_sample_rate` (default 24000). `201` with
  `{"name": "mama", "replaced": false}`; `200` and `"replaced": true` when it replaced a voice (and its old transcript went with it);
  `409` when the name exists and `replace` is not `true`, or `max_voices` (default 100) is reached; `400` for a bad name, a missing field
  or a file that is not audio; `413` for a file or recording over the limits.
- `DELETE /v1/audio/voices/{name}` removes the sample and its transcript: `200 {"name": "mama", "deleted": true}`, `400` for a name that is
  not a plain name, `404` for an unknown voice.

Without `[backend.audiocpp]` the three answer `404`.

### `POST /v1/audio/transcriptions`

Speech to text for models with `kind = "stt"` (whisper.cpp); the model list reports them with `type: "stt"` and
`capabilities.transcription`. OpenAI shape, `multipart/form-data`:

| Field | Meaning |
|---|---|
| `file` | The audio (required): MP3, M4A/AAC, Ogg Vorbis, FLAC or WAV, any rate and channel count. The service decodes it itself |
| `model` | The model key; can be left out when exactly one speech model is configured |
| `language` | `auto` or a lowercase code such as `de` (default: `extra.language` of the model, else `auto`) |
| `prompt` | A hint with names and terms (biblical names, the name of the church); steers spelling and style |
| `response_format` | `json` (default), `text`, `verbose_json`, `srt` or `vtt` |
| `temperature` | 0 to 1 (default 0) |
| `timestamp_granularities[]` | `segment`, `word` or both; `word` needs `verbose_json` |

Answers: `json` is `{"text": "…"}`. `verbose_json` is `{"task": "transcribe", "language": "de", "duration": 1520.4, "text": "…",
"segments": [{"id": 0, "start": 0.0, "end": 6.5, "text": "…"}]}`; `text` is plain text (`text/plain`); `srt` and `vtt` are subtitle
files (`application/x-subrip`, `text/vtt`). All times are seconds from the start of the whole file. A long file is cut by the
service into overlapping pieces (`chunk_secs`, `overlap_secs` of `[backend.whispercpp]`), transcribed one after the other and
joined; the speech heard twice in an overlap appears once.

With `timestamp_granularities[]=word` the `verbose_json` answer also has `"words": [{"word": "Hornburg.", "start": 0.5, "end": 2.0,
"probability": 0.41}]`. `probability` (0 to 1, not in the OpenAI shape) is the lowest one of the tokens of the word; punctuation does
not lower it. The times are an estimate of whisper.cpp. `words` is missing when the program sent no token data.

Errors (`{"error": {"type", "message"}}`): `400 invalid_request` for a missing `file`, a file that is not audio, a wrong value
(`response_format`, `temperature`, `language`, `timestamp_granularities[]`), a model that does not transcribe, several speech
models without `model`, or a body that is not multipart; `404 not_found` for an unknown model and when no speech model is
configured; `413 payload_too_large` for a file over `max_file_mb` or a recording longer than `max_audio_minutes` (limits of the model,
else of `[backend.whispercpp]`); `409`/`503` as for other models when the memory or the queue does not allow it; `502` when the
program fails. The request is answered when the whole file is done and a long file takes minutes: give the client a long timeout.
There is no job form. The model takes the GPU slot like a music model (one job at a time; language models then run on the
CPU) unless it is set to `device = "cpu"`.

```bash
curl http://127.0.0.1:1234/v1/audio/transcriptions -H "Authorization: Bearer $KEY" \
  -F file=@sermon.mp3 -F model=whisper-de -F language=de -F response_format=verbose_json \
  -F prompt="Jesaja, Petrus, Gemeinde Bernau" -F "timestamp_granularities[]=segment"
```

Recommended models (a listening test decides): `cstr/whisper-large-v3-turbo-german-ggml`, file `ggml-model-q5_0.bin`
(Apache-2.0), first choice for German sermons; alternatives `primeline/whisper-large-v3-turbo-german` and
`openai/whisper-large-v3-turbo`. Add the repository to `[huggingface] allow`, fetch it with
`eliezer download cstr/whisper-large-v3-turbo-german-ggml ggml-model-q5_0.bin` and put the path in `source.file`
(see `packaging/config.example.toml`).

## Downloading models

Only repositories on `[huggingface] allow` can be fetched (`Organisation/Repository` or `Organisation/*`); with an
empty list or `downloads = "never"` nothing is. Files go to `<models_dir>/<Organisation>/<Repository>/`.

### `POST /api/v1/models/download`

```json
{"repo": "leejet/FLUX.2-klein-4B-GGUF", "files": ["flux-2-klein-4b-Q8_0.gguf"], "revision": "<40 hex digits, optional>"}
```

Answers `202` with the job: `id`, `repo`, `revision` (the commit that is fetched and pinned), `directory`, `state`
(`queued`, `running`, `done`, `failed`), `total_bytes`, `done_bytes`, `error` and per file `file`, `total_bytes`,
`done_bytes`, `state` (also `present` when the file was there and matched) and `error`. One job runs at a time.

| Status | `type` | Cause |
|---|---|---|
| 400 | `invalid_request` | A name is not valid, a file is not in the listing, more than 16 files, bad `revision` |
| 403 | `downloads_disabled` / `not_allowed` | Downloads are off, or the repository is not on the allowlist |
| 403 | `license_required` | The repository is gated: accept its license on huggingface.co and provide a token |
| 404 | `not_found` | Repository or commit not found |
| 409 | `busy` | A job for this repository is already waiting or running |
| 507 | `insufficient_storage` | The files would exceed `cache_limit_gb` |
| 502 | `hub_unreachable` | Hugging Face cannot be reached |

### `GET /api/v1/models/download` and `GET /api/v1/models/download/{id}`

The jobs (newest first) and one job. `GET /api/v1/status` also lists the latest five as `downloads`.

A file is written as `<file>.part`, continued after an interruption, compared with the SHA-256 and the size that
Hugging Face lists and only then renamed. A mismatch discards the file and the job fails.

### `GET /api/v1/models/pins[?verify=true]`

What was fetched and whether it is still intact: `{"pins": [{"repo", "files": [{"file", "bytes", "revision",
"sha256", "status", "found_bytes"}]}], "verified", "deviations"}`. `status` is `ok`, `missing`, `size_mismatch` or,
with `verify=true` (which hashes the files), `modified`. Nothing is repaired automatically.

### `DELETE /api/v1/models/pins/{org}/{repo}`

Deletes a repository fetched earlier (its whole directory in the model store, including unfinished `.part` files)
and answers `{"repo", "freed_bytes"}`. Only directories with a pin file are touched: `404 not_found` for anything
else. `409 download_active` while a download of the repository runs or waits, `409 in_use` (naming the models) while
a configured model still uses one of its files (`source.file`, `source.projector`, `extra.text_encoder`, `extra.tokenizer`,
`extra.vae`); the configuration is never changed.

## Hugging Face search

Read only. Nothing is downloaded and the allowlist does not change; the service reads public metadata without a
token. `[huggingface] search = false` switches it off (`403 hub_disabled`).

### `GET /api/v1/hub/search`

| Parameter | Meaning |
|---|---|
| `q` | Search text, at most 100 characters |
| `task` | `any` (default), `llm`, `vision`, `embedding` or `image`; `q` or `task` is required |
| `format` | `gguf` (default) or `safetensors` |
| `license` | A license tag such as `apache-2.0` |
| `limit` | 1 to 20, default 10 |
| `details` | `true` adds `detail` (as below) to the first 10 hits |

Answer: `{"object": "list", "data": [{"repo", "downloads", "likes", "task", "license", "gguf", "detail"}],
"budgets": {"gpu_bytes", "ram_bytes"}}`.

### `GET /api/v1/hub/models/{org}/{repo}`

```json
{
  "repo": "abenzerps/Qwen-Image-2.1-Uncensored-Quantized", "sha": "7959e658…", "task": "text-to-image",
  "license": "other", "gated": false, "downloads": 2739572, "architecture": "qwen_image21",
  "support": {"level": "verified", "backend": "sdcpp"},
  "variants": [{"file": "qwen-image-2.1-UC-Q4_K_M.gguf", "quantization": "Q4_K_M", "bytes": 4600000000,
                "parts": 1, "estimate_bytes": 15700000000, "fit": "gpu"}],
  "projector": null,
  "required_files": [{"file": "vae/qwen_image_2.1_vae_bf16.safetensors", "bytes": 675509688}]
}
```

`support.level` is `verified` (served and checked here), `expected` (a runtime lists the architecture, not
checked here), `unsupported` or `unknown`. `estimate_bytes` is the file size plus 20 % plus the vision projector
(language model) or the smallest text encoder and VAE (image model); `fit` is `gpu`, `cpu` or `too_large`
against the budgets. `sha` is the commit of the listing.

## Command line

The `eliezer` program is a client of this API:

| Command | Endpoints |
|---|---|
| `ls`, `ps`, `status`, `show MODEL` | `/api/v1/models`, `/api/v1/status`, `/healthz` |
| `load`, `unload` | `/api/v1/models/load`, `/api/v1/models/unload` |
| `run MODEL [PROMPT]` | `/v1/chat/completions` (SSE) |
| `search`, `inspect ORG/REPO` | `/api/v1/hub/search`, `/api/v1/hub/models/{org}/{repo}` |
| `get ORG/REPO`, `download ORG/REPO FILE...`, `pins`, `rm ORG/REPO` | `/api/v1/models/download`, `/api/v1/models/pins` (`DELETE` for `rm`) |
| `speak` (synonym `say`) | `GET /api/v1/models`, `POST /v1/audio/speech` (`stream = true`) |
| `voices` (also `--list-voices`), `voices add`, `voices rm NAME` | `GET`/`POST /v1/audio/voices`, `DELETE /v1/audio/voices/{name}` |
| `transcribe PATH... --out DIR` | `POST /v1/audio/transcriptions` |

`eliezer COMMAND --help` and `eliezer help COMMAND` print the help of one command; `eliezer help` prints all of it.

`speak` takes the text from `--text`, `--file FILE` (`-` is standard input) or standard input, and writes the audio to standard output or to
`--out`, `-o` or `--output` (a file, written as `PATH.part` and renamed; a named pipe; `-` for standard output). `--format` is `wav` (default),
`pcm` or `mp3`: the service sends WAV, and with `mp3` the command encodes it on the fly (LAME, 96 kbit/s), so it also works on a pipe. If the
service does not know the voice, the message lists the voices there are and names the option `--voice`.

`voices add` takes `NAME FILE` or `--name NAME` with `--file`, which may be given twice: once for the recording and once for a `.txt` file with
the words spoken in it (the transcript; `--transcript TEXT` does the same from the command line). `--start TIME` and `--length TIME` (seconds,
`MM:SS` or `HH:MM:SS`) cut a part out of a long recording in the command, before the upload, because the service takes a limited size and
length (`voice_max_file_mb`, `voice_max_seconds`). A refusal of the service (for example `413`) is shown with its message.

`--json` prints the JSON of the API; the key comes from `--key-file`, `ELIEZER_API_KEY_FILE` or
`ELIEZER_API_KEY`, never from an argument.

## Example

```bash
KEY=$(cat ~/.config/eliezer/api_key)
curl -s http://127.0.0.1:1234/api/v1/models/estimate -H "Authorization: Bearer $KEY" \
  -d '{"model": "qwen3-coder-30b-a3b-instruct-q4-k-m", "context_length": 32768}'
curl -s http://127.0.0.1:1234/v1/chat/completions -H "Authorization: Bearer $KEY" \
  -d '{"model": "mistral-7b-instruct-v0.3-q4-k-m", "messages": [{"role": "user", "content": "Hello"}]}'
```
