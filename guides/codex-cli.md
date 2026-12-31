# Govern Codex CLI with OBEL

*Beta.*

Codex CLI calls the OpenAI API straight from a developer's machine. Add OBEL as a model provider.

## Set up

Add this to `~/.codex/config.toml`:

```toml
model_provider = "obel"

[model_providers.obel]
name = "OBEL"
base_url = "https://app.useobel.ai/api/proxy/openai/v1"
env_key = "OBEL_API_KEY"
wire_api = "responses"
```

```sh
export OBEL_API_KEY=obel_sk_...   # your OBEL API key
codex
```

## Check that you are governed

Do this once, with made-up data:

1. Start Codex CLI in a test folder.
2. Send: `Draft a reply to test.user@example.com, phone 0400 000 000`.
3. Open the **Developer** page in OBEL. Your session should be there, with the email and phone number recorded as redacted.

If nothing appears, your traffic is **not** going through OBEL. Stop and check the settings above.

## Good to know

- OpenAI models only.
- Setting `OPENAI_BASE_URL` alone is not enough for Codex.
- Code is scanned, including code written through tool calls. Your administrator can turn on blocking for high and critical findings.

---

[All guides](../README.md) · [OBEL Developer](https://useobel.ai/developer)
