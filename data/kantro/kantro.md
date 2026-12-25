## Overview

Kantro is a hosted AI API gateway exposing OpenAI Chat Completions, OpenAI Responses, and Anthropic Messages endpoints at `https://kantro.dev/v1`. It preserves each model's native protocol instead of translating requests through a compatibility layer.

## Features

- Native OpenAI Chat Completions, OpenAI Responses, and Anthropic Messages endpoints (non-stream and SSE streaming)
- Bearer API key authentication (`Authorization: Bearer $KANTRO_API_KEY`)
- Per-key spend limits and usage tracking via `GET /v1/key`, plus key management via `/v1/keys`
- Authenticated `GET /v1/models` and public OpenAPI 3.1 spec at `https://kantro.dev/openapi.json`
- CLI setup helper (`npx kantro-setup`) that previews file changes before applying and keeps keys in environment variables

## Pricing

Paid, pay-as-you-go prepaid API balance. See `https://kantro.dev/pricing` for model pricing.

## Deployment

Managed cloud service at `https://kantro.dev`.

## Links

- Website: <https://kantro.dev>
- Docs: <https://kantro.dev/docs>
- OpenAPI: <https://kantro.dev/openapi.json>
- Status: <https://kantro.dev/status>
