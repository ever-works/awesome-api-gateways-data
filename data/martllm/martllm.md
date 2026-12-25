## Overview

MartLLM is a hosted gateway to about 1,440 models, reachable over an OpenAI- and Anthropic-compatible API and over a Model Context Protocol server. Unlike a router that picks a provider for you, it is a marketplace: several providers sell each model at different rates, and a `quote` tool returns the price of one specific call before it runs, so a caller can price an offer rather than discover the bill afterwards. A failed request costs nothing.

## Features

- One API key for chat, image, video, speech, music and transcription.
- `quote` prices a call before it is made; `get_model` and `list_models` are keyless on `/mcp/public`.
- OpenAI- and Anthropic-compatible endpoints, so existing clients work unchanged.
- Per-call pricing shown in Dashboard > Activity; no expiry on the preloaded balance.

## Pricing

Paid, per call, with no free tier and a one-off signup credit only. Rates differ per offer and per model.

## Deployment

Cloud-hosted. MCP endpoint, `https://api.martllm.com/mcp`, with a Bearer key.

## Links

- Website: <https://martllm.com>
- Docs: <https://martllm.com/docs/mcp>
