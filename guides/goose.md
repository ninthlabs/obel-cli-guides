# Govern Goose with OBEL

*Beta.*

Goose calls a model API straight from a developer's machine. Point its OpenAI provider at OBEL.

## Set up

```sh
export OPENAI_HOST=https://app.useobel.ai
export OPENAI_BASE_PATH=api/proxy/openai/v1/chat/completions
export OPENAI_API_KEY=obel_sk_...   # your OBEL API key
goose configure                     # choose the OpenAI provider
```

## Check that you are governed

Do this once, with made-up data:

1. Start Goose in a test folder.
2. Send: `Draft a reply to test.user@example.com, phone 0400 000 000`.
3. Open the **Developer** page in OBEL. Your session should be there, with the email and phone number recorded as redacted.

If nothing appears, your traffic is **not** going through OBEL. Stop and check the settings above.

## Good to know

- Only the OpenAI provider is routed through OBEL. Other Goose providers go direct.
- Code is scanned. Your administrator can turn on blocking for high and critical findings.

---

[All guides](../README.md) · [OBEL Developer](https://useobel.ai/developer)
