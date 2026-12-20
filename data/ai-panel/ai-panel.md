## Overview

ai-panel is a self-hosted AI API gateway written in Go (Kratos) with a React console. It puts upstream keys from OpenAI, Anthropic, Google, DeepSeek, OpenRouter and other OpenAI-compatible vendors behind one OpenAI- and Anthropic-compatible endpoint.

Includes the tools to resell model access: per-customer keys, prepaid balances, price multipliers and recharge packages. Resellers must check that this is allowed by their upstream providers' terms.

## Features

- OpenAI- and Anthropic-compatible endpoints with cross-protocol conversion
- Upstream key pools with priority tiers, health checks, cooldown and failover before the first byte
- Per-customer `sk-` keys with RPM, TPM and concurrency limits
- Per-key usage metering and prepaid balances

## Pricing

Free and open source under the MIT license. The maintainer also offers help with deployment.

## Deployment

Self-hosted: a single Docker image (gateway and console), Docker Compose or a one-command VPS install. SQLite by default, PostgreSQL optional.

## Links

- Repository: <https://github.com/ai-dashboad/ai-panel>
- Docs: <https://docs.ai.dtok.io>