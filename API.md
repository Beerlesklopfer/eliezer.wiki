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
| 409 | `busy` | The model is still in use (unload) |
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
`image`), `key`, `display_name`, `max_context_length`, `size_bytes`, `capabilities` (`vision`, and
`reasoning` with `allowed_options` and `default` when the model has reasoning options) and `loaded_instances`
(`id`, `config.context_length`, `config.parallel`). Fields that are not known are left out.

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
               "kv_cache_bytes": 3221225472, "overhead_bytes": 500000000, "vision_bytes": 0},
  "pools": {
    "gpu": {"budget_bytes": 22000000000, "free_bytes": 22000000000, "free_after_eviction_bytes": 22000000000,
            "fits_budget": false, "fits_now": false, "fits_after_eviction": false, "max_context_length": 29500},
    "cpu": {"budget_bytes": 36000000000, "…": "…"}
  }
}
```

(The figures are an example.) `basis` is `calculated` (weights, architecture and context), `configured`
(`vram_gb` of the model) or `measured`. `pools.cpu` appears only when a RAM budget is set.
`max_context_length` is the largest context that fits the pool's budget, or `null` when none does. Clients should
use this endpoint instead of estimating from the file size.

## Chat and text

### `POST /v1/chat/completions`

OpenAI-compatible. `model` selects the model by key; a model that is not loaded is started and the request waits
in the queue. Supported: `messages`, `stream` (SSE, forwarded as it is produced), `stream_options.include_usage`,
`temperature`, `top_p`, `max_tokens`, `stop`, `tools`, `tool_choice`, `response_format` (JSON schema) and
`reasoning_effort` (`none`, `minimal`, `low`, `medium`, `high`, `xhigh`). A value that is not in the model's
`reasoning.options` is answered with 400; without the field the model's default applies. The last chunk of a
stream carries `usage`, and Eliezer adds `"eliezer": {"ttft_ms", "gen_ms", "tokens"}` for cross-checks.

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

OpenAI form for models with `kind = "image"` (`prompt`, `n`, `size`, `response_format = "b64_json"`), answer
`{"created": <unix>, "data": [{"b64_json": "…"}]}`. The image runtime (stable-diffusion.cpp, M6) is not connected
yet.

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
