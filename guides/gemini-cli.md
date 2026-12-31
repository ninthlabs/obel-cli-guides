# Govern Gemini CLI with OBEL

*Beta.*

Gemini CLI calls the Gemini API straight from a developer's machine. Point it at OBEL's Google route.

## Set up

```sh
export GOOGLE_GEMINI_BASE_URL=https://app.useobel.ai/api/proxy/google
export GEMINI_API_KEY=obel_sk_...   # your OBEL API key
gemini
```

Sign in with the API key option, not a Google account.

## Check that you are governed

Do this once, with made-up data:

1. Start Gemini CLI in a test folder.
2. Send: `Draft a reply to test.user@example.com, phone 0400 000 000`.
3. Open the **Developer** page in OBEL. Your session should be there, with the email and phone number recorded as redacted.

If nothing appears, your traffic is **not** going through OBEL. Stop and check the settings above.

## Good to know

- Personal data and secrets are scrubbed from your prompts and from tool results, including the contents of files the agent reads.
- Code is scanned, including code written through tool calls. Your administrator can turn on blocking for high and critical findings.

---

[All guides](../README.md) · [OBEL Developer](https://useobel.ai/developer)
