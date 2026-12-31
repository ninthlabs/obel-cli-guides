# Govern Claude Code with OBEL

*Generally available.*

Claude Code calls a model API straight from a developer's machine, so your chat plan's policies never see it. OBEL sits in that path.

## Set up

```sh
export ANTHROPIC_BASE_URL=https://app.useobel.ai/api/proxy/anthropic
export ANTHROPIC_API_KEY=obel_sk_...   # your OBEL API key
claude
```

If Claude Code is signed in to an Anthropic account and warns of an auth conflict, run `claude /logout` first.

## Check that you are governed

Do this once, with made-up data:

1. Start Claude Code in a test folder.
2. Send: `Draft a reply to test.user@example.com, phone 0400 000 000`.
3. Open the **Developer** page in OBEL. Your session should be there, with the email and phone number recorded as redacted.

If nothing appears, your traffic is **not** going through OBEL. Stop and check the settings above.

## Good to know

- Personal data and secrets are scrubbed from your prompts, the system prompt and tool results, including the contents of files the agent reads.
- Prompt injection detection, code scanning and repository attribution are policy packs your administrator switches on.
- Code is scanned, including code written through tool calls. Your administrator can turn on blocking for high and critical findings.

---

[All guides](../README.md) · [OBEL Developer](https://useobel.ai/developer)
