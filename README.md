# OBEL CLI guides

Setup guides for governing AI coding tools at the API layer with [OBEL Defensive Intelligence](https://useobel.ai) (useobel.ai), an AI governance gateway.

AI coding tools such as Claude Code, Aider, Gemini CLI, Goose and Codex CLI call a model API directly from the developer's machine, so an enterprise chat plan and its policies never see that traffic. OBEL sits in that request path. Point the tool at the OBEL proxy with two environment variables. No SDK changes, no per-developer config.

## Supported tools

| Tool | Maker | Status | OBEL route |
| --- | --- | --- | --- |
| [Claude Code](guides/claude-code.md) | Anthropic | GA | Anthropic |
| [Aider](guides/aider.md) | Aider | Beta | OpenAI-compatible |
| [Gemini CLI](guides/gemini-cli.md) | Google | Beta | Google |
| [Goose](guides/goose.md) | Block | Beta | OpenAI-compatible |
| [Codex CLI](guides/codex-cli.md) | OpenAI | Beta | OpenAI-compatible |

Any other tool that sets `ANTHROPIC_BASE_URL` or `OPENAI_BASE_URL` can be routed through OBEL, as can raw Anthropic and OpenAI SDK calls.

## Quick start

```sh
# Claude Code
export ANTHROPIC_BASE_URL=https://app.useobel.ai/api/proxy/anthropic
export ANTHROPIC_API_KEY=obel_sk_...

# Aider, Goose, Codex CLI
export OPENAI_BASE_URL=https://app.useobel.ai/api/proxy/openai/v1
export OPENAI_API_KEY=obel_sk_...

# Gemini CLI
export GEMINI_API_URL=https://app.useobel.ai/api/proxy/google/v1beta
export GEMINI_API_KEY=obel_sk_...
```

`obel_sk_...` is a placeholder. Use your own OBEL API key.

## What OBEL does to every request

- **PII and secrets scrubbed** before the bytes leave your network, with each redaction recorded in the audit vault.
- **Prompt injection detected** in user messages and every `tool_result` block, with rules that can log, warn or block.
- **Generated code scanned** against OWASP Top 10 patterns before it reaches the editor.
- **Every session attributed** to a developer and a repository.

## Pricing

OBEL Developer is $29 per seat per month. See [https://useobel.ai/developer](https://useobel.ai/developer).

## About

OBEL is built by [ninthLABS Ventures](https://ninthlabs.ai). This repository holds the public setup guides. The product itself is not open source. The same guides are published at [https://useobel.ai/developer](https://useobel.ai/developer).
