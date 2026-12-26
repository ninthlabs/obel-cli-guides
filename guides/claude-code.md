# Govern Claude Code at the API layer with OBEL

*Generally available. Part of [OBEL Defensive Intelligence](https://useobel.ai) (useobel.ai).*

Claude Code sends requests straight from the developer's machine to the Anthropic API. That traffic never passes through your enterprise chat plan, so none of your AI policy applies to it. OBEL sits in that request path. Point Claude Code at OBEL with two environment variables and every session is scrubbed, scanned and attributed.

## Set up Claude Code with OBEL

Set these two variables in the environment Claude Code launches from, for example in your shell profile. They use the OBEL Anthropic route. The key is an OBEL API key, which starts with `obel_sk_`.

```sh
export ANTHROPIC_BASE_URL=https://app.useobel.ai/api/proxy/anthropic
export ANTHROPIC_API_KEY=obel_sk_...
```

Two env vars. No SDK changes. No per-developer config.

## What OBEL does to every Claude Code request

- **PII and secrets scrubbed.** Emails, phone numbers, credit cards, API keys and connection strings are stripped before the bytes leave your network. Every redaction is recorded in the audit vault.
- **Prompt injection detected.** User messages and every `tool_result` block are scanned for injection patterns, including hidden directives in files the agent reads. Rules can log, warn or block.
- **Generated code scanned.** Code blocks in the response are checked against OWASP Top 10 patterns before they reach the editor. Findings are logged as security events linked to the session.
- **Every session attributed.** Requests are tied to a developer and a repository, so security and audit teams can see who used which tool on what.

## Questions

**Does Claude Code need code or SDK changes?**  
No. It is two environment variables, with no SDK changes and no per-developer configuration.

**What happens to sensitive data in a prompt?**  
It is scrubbed at the proxy before the request leaves your network. The developer sees clean output, the model provider sees clean input, and the audit log records what was removed.

**Does OBEL check what the model writes back?**  
Yes. Code blocks in responses are scanned for OWASP Top 10 patterns such as SQL built from string concatenation, hardcoded secrets and `eval()` on user input, and findings are logged against the session.

**What does it cost?**  
OBEL Developer is $29 per seat per month.

**What if I use something other than Claude Code?**  
Any tool that sets `ANTHROPIC_BASE_URL` or `OPENAI_BASE_URL` can be routed through OBEL, as can raw Anthropic and OpenAI SDK calls.

## Other tools

- [Aider](aider.md)
- [Gemini CLI](gemini-cli.md)
- [Goose](goose.md)
- [Codex CLI](codex-cli.md)

---

[Start governing at $29 per seat per month](https://useobel.ai/developer) · [Claude Code guide on useobel.ai](https://useobel.ai/developer/claude-code)
