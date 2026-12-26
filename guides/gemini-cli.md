# Govern Gemini CLI at the API layer with OBEL

*Beta. Part of [OBEL Defensive Intelligence](https://useobel.ai) (useobel.ai).*

Gemini CLI sends requests straight from the developer's machine to the Gemini API. That traffic never passes through your enterprise chat plan, so none of your AI policy applies to it. OBEL sits in that request path. Point Gemini CLI at OBEL with two environment variables and every session is scrubbed, scanned and attributed.

## Set up Gemini CLI with OBEL

Set these two variables in the environment Gemini CLI launches from, for example in your shell profile. They use the OBEL Google route. The key is an OBEL API key, which starts with `obel_sk_`.

```sh
export GEMINI_API_URL=https://app.useobel.ai/api/proxy/google/v1beta
export GEMINI_API_KEY=obel_sk_...
```

Two env vars. No SDK changes. No per-developer config.

## What OBEL does to every Gemini CLI request

- **PII and secrets scrubbed.** Emails, phone numbers, credit cards, API keys and connection strings are stripped before the bytes leave your network. Every redaction is recorded in the audit vault.
- **Prompt injection detected.** User messages and every `tool_result` block are scanned for injection patterns, including hidden directives in files the agent reads. Rules can log, warn or block.
- **Generated code scanned.** Code blocks in the response are checked against OWASP Top 10 patterns before they reach the editor. Findings are logged as security events linked to the session.
- **Every session attributed.** Requests are tied to a developer and a repository, so security and audit teams can see who used which tool on what.

## Questions

**Does Gemini CLI need code or SDK changes?**  
No. It is two environment variables, with no SDK changes and no per-developer configuration.

**What happens to sensitive data in a prompt?**  
It is scrubbed at the proxy before the request leaves your network. The developer sees clean output, the model provider sees clean input, and the audit log records what was removed.

**Does OBEL check what the model writes back?**  
Yes. Code blocks in responses are scanned for OWASP Top 10 patterns such as SQL built from string concatenation, hardcoded secrets and `eval()` on user input, and findings are logged against the session.

**What does it cost?**  
OBEL Developer is $29 per seat per month.

**What if I use something other than Gemini CLI?**  
Any tool that sets `ANTHROPIC_BASE_URL` or `OPENAI_BASE_URL` can be routed through OBEL, as can raw Anthropic and OpenAI SDK calls.

## Other tools

- [Claude Code](claude-code.md)
- [Aider](aider.md)
- [Goose](goose.md)
- [Codex CLI](codex-cli.md)

---

[Start governing at $29 per seat per month](https://useobel.ai/developer) · [Gemini CLI guide on useobel.ai](https://useobel.ai/developer/gemini-cli)
