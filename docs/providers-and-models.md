# API surface

ai-proxy is a transparent reverse proxy: whatever path you send is forwarded
verbatim to the configured `upstream_url`. The paths below are the ones the
current upstream exposes. Each provider preserves its native API shape, so
you can point existing SDKs at the proxy by only changing the base URL.

The **paths are stable** — the `/<provider>/<version>/...` prefix does not
change. The **model catalogue does change** over time; the tables below are
snapshots.

In the examples below, `$BASE` is the proxy's base URL (whatever host it is
deployed to).

_Model lists below are as of 2026-12-07._

## Anthropic — `/anthropic/v1/...`

Native Anthropic Messages API. Point Anthropic SDKs at `$BASE/anthropic` as
their base URL.

- Models: `GET /anthropic/v1/models`
- Messages: `POST /anthropic/v1/messages`

### Models

| Model ID |
|---|
| `claude-haiku-4-5` |
| `claude-haiku-5-5` |
| `claude-opus-4-5` |
| `claude-opus-4-6` |
| `claude-opus-4-7` |
| `claude-opus-4-8` |
| `claude-opus-5-5` |
| `claude-sonnet-4-5` |
| `claude-sonnet-4-6` |
| `claude-sonnet-4-6[1m]` |
| `claude-sonnet-5-5` |

## OpenAI — `/openai/v1/...`

Native OpenAI API. Point OpenAI SDKs at `$BASE/openai/v1` as their base URL.

- Models: `GET /openai/v1/models`
- Chat: `POST /openai/v1/chat/completions`
- Embeddings: `POST /openai/v1/embeddings`

### Models

| Model ID |
|---|
| `gpt-4.1` |
| `gpt-4.1-mini` |
| `gpt-5` |
| `gpt-5-mini` |
| `gpt-5.4` |
| `gpt-5.5` |
| `gpt-5.6-luna` |
| `gpt-5.6-sol` |
| `gpt-5.6-terra` |
| `gpt-6-astra` |
| `gpt-6-luna` |
| `gpt-6.1-sol` |
| `gpt-6.1-terra` |
| `text-embedding-3-large` |
| `text-embedding-3-small` |

## Google Gemini — `/gemini/v1beta/...`

Native Google Generative Language API. Note the version is `v1beta`, not `v1`.

- Models: `GET /gemini/v1beta/models`
- Generate: `POST /gemini/v1beta/models/<model>:generateContent`
- Token count: `POST /gemini/v1beta/models/<model>:countTokens`
- Embed: `POST /gemini/v1beta/models/<model>:embedContent`

### Models

| Model ID |
|---|
| `gemini-2.5-flash` |
| `gemini-2.5-flash-lite` |
| `gemini-2.5-pro` |
| `gemini-3.1-flash-lite` |
| `gemini-3.5-flash` |
| `gemini-3.8-flash` |
| `gemini-4-argon` |
| `gemini-4-carbon` |
| `gemini-4-hydrogen` |
| `gemini-4-neon` |
| `gemini-embedding` |
| `gemini-embedding-2` |

## Perplexity — `/litellm/v1/...`

Perplexity Sonar models provide web-search-augmented responses with source
citations. They are served through the LiteLLM endpoint; there is no
dedicated `/perplexity/` route. Citations are returned in an
`extensions.citations[]` field on each message.

- Models: `GET /litellm/v1/models`
- Chat: `POST /litellm/v1/chat/completions`

### Models

| Model ID |
|---|
| `sonar` |
| `sonar-pro` |

## LiteLLM (unified) — `/litellm/v1/...`

Unified OpenAI-compatible endpoint. A single base URL serves every model
listed above — Anthropic, OpenAI, Gemini and Perplexity — so any
OpenAI-compatible tool can reach them by pointing at `$BASE/litellm/v1`
and switching the `model` field. `GET /litellm/v1/models` returns the full
combined list.

- Models: `GET /litellm/v1/models`
- Chat: `POST /litellm/v1/chat/completions`
- Embeddings: `POST /litellm/v1/embeddings`

## Refreshing this document

This document is generated. Do not edit it by hand — edit `scripts/providers.yaml`
and run:

```bash
make generate-docs
```
