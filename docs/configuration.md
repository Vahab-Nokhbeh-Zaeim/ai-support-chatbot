# Configuration and secret handling

The app reads settings from its process environment. An unset `OPENAI_API_KEY` is a safe default: the app uses the local FAQ in offline mode and does not send questions to an LLM provider.

## Settings

| Variable | Default | Purpose |
|---|---|---|
| `OPENAI_API_KEY` | Unset | Enables LLM mode when set. Keep the value in your operating system or hosting provider's secret settings. |
| `OPENAI_MODEL` | `gpt-4o-mini` | Model name sent to the configured endpoint. |
| `OPENAI_BASE_URL` | `https://api.openai.com/v1` | OpenAI-compatible API endpoint. In LLM mode, the current question, retrieved FAQ context, and recent session messages are sent to this endpoint. |
| `FAQ_PATH` | `data/faq.json` | Local FAQ file path. |
| `UNANSWERED_LOG` | `data/unanswered.jsonl` | Local unanswered-question log. Set it to an empty value to disable logging. Logged questions may contain personal information. |

When `OPENAI_API_KEY` is empty or unset, `/health` reports `"mode":"offline"`. The service returns a matching local FAQ answer or a fixed fallback, and no LLM endpoint is called.

## Keep keys out of the repository

- Never put an API key in browser JavaScript, the README, sample requests, or committed source files.
- `.gitignore` excludes `.env` and other `.env.*` files. `.env.example` contains an empty key placeholder and is safe to commit.
- The app does not load a `.env` file by itself. For a local Python run, set the variable in the shell or your operating system. For Docker, a local ignored file can be passed with `--env-file .env`. On a hosting platform, use its secret/environment-variable settings.
- If a key has been committed or shared, revoke it at its provider and create a replacement.

For a local offline run, clear any key in the current terminal before starting the app:

```powershell
$env:OPENAI_API_KEY = ""
```

```bash
unset OPENAI_API_KEY
```
