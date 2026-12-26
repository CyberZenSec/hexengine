---
name: hexengine
description: Discover a local HexEngine server, check Snapdragon model fit, manage GGUF files with hexnpu, and call the OpenAI or Anthropic APIs.
---

# HexEngine

## Find a server first

Run `hexnpu status --json` before starting a server or probing hardware. Exit 0 means
the recorded PID exists on Linux. Confirm readiness with `GET /health`. An idle server
can release CDSP between requests while keeping its HTTP listener open.

Exit 1 includes a `hint`. Check `stale_state`, `code` and `state_file`. A missing file
can mean the server could not write state. Check the service configuration before
starting another instance. Use `--state-file PATH` to read a specific record.

Serve and status use the first available location in this order.

1. `$HEXENGINE_STATE_FILE`
2. `$XDG_STATE_HOME/hexengine/state.json`
3. `$HOME/.local/state/hexengine/state.json`
4. `$LOCALAPPDATA/hexengine/state.json` when HOME is absent

## Choose a model

- `hexnpu list --json` returns `models[]` with names, paths, sizes and architecture hints.
  Add a directory with `hexnpu list /path/to/models --json`.
- When a download is requested, use `hexnpu pull owner/repo filename.gguf --json`.
  Read `saved` for the path. Pass `--dir PATH` to override `HEXENGINE_MODELS_DIR`
  or its default `~/.local/share/hex/models`.
- When CDSP is free, run `hexnpu doctor --json` for hardware and
  `hexnpu doctor --json model.gguf --ctx 4096` for fit. Inspect `ready`, `fastrpc`,
  `model_fit.verdict`, `model_fit.recommended_backend` and `model_fit.reason`.
  A GPU or CPU fit can succeed without a working NPU.
- Use `hexnpu plan-moe model.gguf --json` for memory estimates or
  `hexnpu embed model.gguf "sample text" --pooling mean --json` for local CPU vectors.

Read stdout as one JSON object even on nonzero exit. On failure, inspect `ok`,
`code`, `error` and `hint`.

## Keep Hexagon safe

Allow **one active CDSP session**. Reuse a running server. Doctor can briefly open
CDSP, so avoid it during an active session. Never use `kill -9` on a CDSP process
or unload `fastrpc`. For an authorized shutdown use Ctrl+C or SIGTERM and wait for exit.

When starting a new server is appropriate and CDSP is free, use
`hexnpu serve model.gguf --host 127.0.0.1 --port 8089`. Managed services can use
`--model PATH --alias ID --api-key-file PATH --no-model-switch`. Keep keys out
of logs and state files. A locked chat server rejects transcription requests.

## Call the local API

Use the trusted `base_url` from status. It excludes `/v1`. For a protected server,
send the configured key in `Authorization: Bearer <key>` or `x-api-key` on
`/v1/*` requests. Health is public. The examples assume an unauthenticated
loopback server. Use the advertised alias when set, or the active model ID from
`GET /v1/models`.

```sh
state=$(hexnpu status --json) || exit 1
base=$(printf '%s' "$state" | jq -er '.base_url') || exit 1
curl --noproxy '*' -fsS "$base/health"
curl --noproxy '*' -fsS "$base/v1/models"
model=$(printf '%s' "$state" | jq -r 'if .alias == "" then .model else .alias end')
chat=$(jq -nc --arg model "$model" '{model:$model,max_tokens:64,messages:[{role:"user",content:"Hello"}]}')
curl --noproxy '*' -fsS "$base/v1/chat/completions" --json "$chat"
curl --noproxy '*' -fsS "$base/v1/messages" --json "$chat"
curl --noproxy '*' -fsS "$base/v1/embeddings" --json '{"input":["one","two"],"pooling":"mean"}'
```

Read OpenAI chat text from `choices[0].message.content`, Anthropic text from
`content[]` text blocks and vectors from `data[].embedding`. For speech, use a
server configured for ASR. A transcription can switch the resident model.

```sh
curl --noproxy '*' -fsS "$base/v1/audio/transcriptions" -F file=@audio.wav -F language=en
```
