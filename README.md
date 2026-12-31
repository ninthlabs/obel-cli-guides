# OBEL CLI guides

**Your developers' AI coding tools send code to model providers. Can you see what goes out?**

Tools such as Claude Code, Codex CLI and Aider call a model API straight from a developer's machine, so your chat plan and its policies never see that traffic. [OBEL](https://useobel.ai) is an AI governance gateway that sits in the path: point the tool at OBEL, use an OBEL API key, and keep working the way you did.

## 60-second start (Claude Code)

```sh
export ANTHROPIC_BASE_URL=https://app.useobel.ai/api/proxy/anthropic
export ANTHROPIC_API_KEY=obel_sk_...   # your OBEL API key
claude
```

`obel_sk_...` is a placeholder. Never commit a real key.

## Guides

| Tool | Status |
| --- | --- |
| [Claude Code](guides/claude-code.md) | Generally available |
| [Aider](guides/aider.md) | Beta |
| [Goose](guides/goose.md) | Beta |
| [Gemini CLI](guides/gemini-cli.md) | Beta |
| [Codex CLI](guides/codex-cli.md) | Beta |

Each guide ends with a short check that proves your traffic is going through OBEL.

## What you get

- **Less leaves your hands.** Personal data and secrets are scrubbed before a request reaches the model provider.
- **An audit trail.** Sessions are recorded against the developer who ran them.
- **Policy packs.** Prompt injection rules, code security checks and repository attribution (Claude Code) that your administrator switches on, with optional blocking of high and critical code findings.

Requests are processed by the OBEL service before they are forwarded to the model provider.

## Get started

[OBEL Developer](https://useobel.ai/developer) is $29 per seat per month.

OBEL is built by [ninthLABS Ventures](https://ninthlabs.ai). These guides are public; the product is not open source.
