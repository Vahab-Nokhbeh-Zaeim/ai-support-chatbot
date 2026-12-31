# AI Support Chatbot

A customer-support chatbot API built with **FastAPI**. It answers questions from a FAQ knowledge base using **retrieval-augmented generation (RAG)**: the most relevant FAQ entries are retrieved with TF-IDF and passed to an LLM as context, so answers stay grounded in your own content.

![tests](https://github.com/Vahab-Nokhbeh-Zaeim/ai-support-chatbot/actions/workflows/tests.yml/badge.svg)

## Features

- **RAG pipeline**: TF-IDF retrieval over a JSON knowledge base, implemented from scratch
- **Persian and English**: bilingual chat UI and FAQ, Persian text normalization (Arabic ي/ك, half-spaces, Persian digits, plural endings) and replies in the customer's language. The Persian UI uses locally installed B Titr, with Vazirmatn as a fallback
- Works with **any OpenAI-compatible API** (OpenAI, local models, other providers)
- **Offline mode**: without an API key the bot answers with the best matching FAQ entry
- Short per-session conversation memory
- Returns the source questions used for every answer
- **Unanswered-questions log**: questions the FAQ cannot answer are saved to a file and ranked, so you know which entries to add next
- Input validation with Pydantic, auto-generated OpenAPI docs
- Docker support and automated tests

## Demo

![Bilingual support chatbot demo using fictional messages](docs/assets/chat-demo.svg)

The screenshot and walkthrough use fictional questions and contain no customer information. The walkthrough demonstrates one English question and one Persian question in offline mode, with unanswered-question logging disabled for the demo.

For a compact live presentation with run, health, sample prompts, expected answers and cleanup steps, see [How to Demo the Chatbot](docs/how-to-demo.md).

1. Start the app using the steps in [Quick Start](#quick-start).
2. Follow the [offline demo scenario](docs/demo-scenario.md) to ask one fictional question in English and one in Persian.
3. Use the [configuration guide](docs/configuration.md) to enable an OpenAI-compatible provider when you want to demonstrate LLM mode.

Report a problem in [Issues](https://github.com/Vahab-Nokhbeh-Zaeim/ai-support-chatbot/issues) or [open a new issue](https://github.com/Vahab-Nokhbeh-Zaeim/ai-support-chatbot/issues/new).

## How It Works

```mermaid
flowchart TD
    A[Chat page or API client] --> B[POST /chat]
    B --> C[Validate and normalize the message]
    C --> D[TF-IDF search over FAQ questions and answers]
    D --> E{FAQ matches found?}
    E -->|Yes| H{LLM configured?}
    E -->|No| F{Unanswered log enabled?}
    F -->|Yes| G[Append question to unanswered.jsonl]
    F -->|No| H
    G --> H
    H -->|No| I[Offline: return best FAQ answer or fallback]
    H -->|Yes| J[Build prompt with FAQ context and session history]
    J --> K[LLM creates a grounded answer]
    I --> L[Return answer, sources, and mode]
    K --> L
```

## Quick Start

Requires Python 3.10 or newer. The app starts in **offline mode** when `OPENAI_API_KEY` is unset or empty; it uses the local FAQ and does not call an LLM provider. A key is optional.

### Windows (PowerShell)

```powershell
git clone https://github.com/Vahab-Nokhbeh-Zaeim/ai-support-chatbot.git
cd ai-support-chatbot
py -3 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
$env:OPENAI_API_KEY = ""
python -m uvicorn app.main:app --reload
```

If PowerShell blocks virtual-environment activation, run `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass` in that terminal, then activate again. This changes the policy only for the current PowerShell process.

### Linux

```bash
git clone https://github.com/Vahab-Nokhbeh-Zaeim/ai-support-chatbot.git
cd ai-support-chatbot
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
unset OPENAI_API_KEY
python -m uvicorn app.main:app --reload
```

Open http://127.0.0.1:8000 for the bilingual chat page, http://127.0.0.1:8000/health to confirm the service reports `"mode":"offline"`, and http://127.0.0.1:8000/docs for interactive API documentation. The chat page uses the same `/chat`, `/health` and session-reset endpoints as the API.

By default, questions with no matching FAQ entry are written to `data/unanswered.jsonl` on the local machine. To disable that log for the current terminal session, set `UNANSWERED_LOG` to an empty value before starting the app: `$env:UNANSWERED_LOG = ""` in PowerShell, or `export UNANSWERED_LOG=""` in Linux.

## Modes and data handling

| Mode | When it is used | What happens |
|---|---|---|
| `offline` | `OPENAI_API_KEY` is empty or unset | The app searches the local FAQ and returns its best matching answer. If nothing matches, it returns a fixed fallback. No LLM provider is called. |
| `llm` | `OPENAI_API_KEY` is set | The app sends the current question, matching FAQ context, and up to six recent conversation messages to the endpoint in `OPENAI_BASE_URL` (OpenAI by default). Conversation history stays in memory and is cleared by restarting the app or using the reset endpoint. |

When a question has no FAQ match, the original question text, detected language, and timestamp are written to `data/unanswered.jsonl` by default. This file is local and git-ignored; it does not include a session ID. It can still contain personal information if someone types it into chat. Set `UNANSWERED_LOG` to an empty value to disable logging. Clearing a chat session does not remove a logged question.

All request, response, and log examples in this README are fictional. Do not use real customer details, passwords, or payment information in sample requests.

### Configuration

| Variable | Default | Description |
|---|---|---|
| `OPENAI_API_KEY` | — | Enables LLM mode. Without it the bot runs in offline mode |
| `OPENAI_MODEL` | `gpt-4o-mini` | Model name |
| `OPENAI_BASE_URL` | `https://api.openai.com/v1` | Any OpenAI-compatible endpoint |
| `FAQ_PATH` | `data/faq.json` | Path to the knowledge base |
| `UNANSWERED_LOG` | `data/unanswered.jsonl` | Where unanswered questions are saved. Set it to an empty value to turn the log off |

For safe local and host configuration, including how to keep API keys out of Git, see the [configuration guide](docs/configuration.md).

## API

The examples below use fictional messages and offline mode. Never include API keys in request bodies or committed files; for LLM mode, configure the key outside Git as described in the [configuration and secret handling guide](docs/configuration.md).

| Method | Path | Description |
|---|---|---|
| `GET` | `/health` | Service status and mode (`llm` or `offline`) |
| `POST` | `/chat` | Ask a question |
| `GET` | `/unanswered?limit=20` | Most common questions the FAQ could not answer |
| `DELETE` | `/chat/{session_id}` | Clear a session's history |

```bash
curl -X POST http://127.0.0.1:8000/chat \
  -H "Content-Type: application/json" \
  -d '{"message": "Can I return a product?", "session_id": "demo-session"}'
```

```json
{
  "answer": "Yes. You can return any unused product within 7 days of delivery...",
  "sources": ["Can I return a product?"],
  "mode": "offline"
}
```

```bash
curl -X POST http://127.0.0.1:8000/chat \
  -H "Content-Type: application/json" \
  -d '{"message": "میخوام کالا رو مرجوع کنم"}'
```

```json
{
  "answer": "بله. هر کالای استفاده‌نشده را تا ۷ روز پس از تحویل می‌توانید مرجوع کنید...",
  "sources": ["آیا امکان مرجوع کردن کالا وجود دارد؟"],
  "mode": "offline"
}
```

The retriever normalizes Persian text before matching, so `پيگيري` (Arabic keyboard), `پیگیری`, `سفارش‌ها` and `سفارشها` all find the same entries.

## Improving the FAQ with unanswered questions

When the retriever finds no matching FAQ entry, the original message is appended to `data/unanswered.jsonl` (one JSON object per line, Persian text stored as readable UTF-8). This happens in both offline and LLM mode; an LLM answer that is uncertain is not logged when the retriever found a match:

```json
{"time": "2026-11-21T09:30:12+00:00", "language": "fa", "message": "کارت هدیه دارید؟"}
```

`GET /unanswered` groups questions that differ only in spelling, punctuation or keyboard (`كارت هديه` and `کارت هدیه دارید؟` count as one) and lists the most frequent first:

For the FAQ JSON format, bilingual entry examples, and a safe editing workflow, see [FAQ authoring guide](docs/faq-authoring.md).

```json
{
  "total": 3,
  "questions": [
    {"question": "كارت هديه داريد", "count": 2, "language": "fa", "last_asked": "2026-11-21T09:41:03+00:00"},
    {"question": "Is there a store in Tabriz?", "count": 1, "language": "en", "last_asked": "2026-11-21T09:35:47+00:00"}
  ]
}
```

Each entry stores the original message text, its detected language and a UTC timestamp. Session IDs are not stored, but message text is kept as submitted and may contain personal information. Do not include passwords, payment details or other sensitive information in chat messages. Set `UNANSWERED_LOG` to an empty value to disable the log. The log file is git-ignored, and `DELETE /chat/{session_id}` clears only in-memory conversation history; it does not erase logged questions.

## Next release draft

The [next-release notes draft](docs/release-notes-draft.md) summarizes current capabilities and follow-up work. It is a planning document, not a released version or release date.

## Docker

```bash
docker build -t ai-support-chatbot .
docker run -p 8000:8000 ai-support-chatbot
```

This command runs offline. To enable LLM mode, provide the API key through a local ignored environment file or your host's secret settings; see the [configuration guide](docs/configuration.md).

## Running Tests

```bash
pip install -r requirements-dev.txt
pytest
```

## License

[MIT](LICENSE) © Vahab Nokhbeh Zaeim
