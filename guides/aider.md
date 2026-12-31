# Govern Aider with OBEL

*Beta.*

Aider calls a model API straight from a developer's machine. Point its OpenAI-compatible connection at OBEL.

## Set up

```sh
export OPENAI_API_BASE=https://app.useobel.ai/api/proxy/openai/v1
export OPENAI_API_KEY=obel_sk_...   # your OBEL API key
aider --model openai/<model-id-from-your-OBEL-model-list>
```

## Check that you are governed

Do this once, with made-up data:

1. Start Aider in a test folder.
2. Send: `Draft a reply to test.user@example.com, phone 0400 000 000`.
3. Open the **Developer** page in OBEL. Your session should be there, with the email and phone number recorded as redacted.

If nothing appears, your traffic is **not** going through OBEL. Stop and check the settings above.

## Good to know

- **Keep the `openai/` prefix.** Another prefix (for example `mistral/` or `anthropic/`) can make Aider call that provider directly, bypassing OBEL.
- The same applies to any separate weak or editor model you configure.
- Code is scanned. Your administrator can turn on blocking for high and critical findings.

---

[All guides](../README.md) · [OBEL Developer](https://useobel.ai/developer)
