# How to Demo the Chatbot

This demo uses fictional questions and the local FAQ. It runs offline and does not need an API key.

## Start

Open PowerShell in the repository folder. If the project dependencies are not installed yet, run the setup commands from the [README Quick Start](../README.md#quick-start). Then start the app in a separate demo terminal:

```powershell
.\.venv\Scripts\Activate.ps1
$env:OPENAI_API_KEY = ""
$env:UNANSWERED_LOG = ""
python -m uvicorn app.main:app --reload
```

Open `http://127.0.0.1:8000` for the chat page. Check the mode at `http://127.0.0.1:8000/health`:

```json
{"status":"ok","mode":"offline"}
```

## Try two questions

Ask in English:

```text
How long does shipping take?
```

Expected answer:

```text
Orders inside Iran are delivered in 2 to 4 business days. Express delivery in Tehran takes 24 hours.
```

Ask in Persian:

```text
چطور سفارشم را پیگیری کنم؟
```

Expected answer:

```text
بعد از ارسال سفارش، کد رهگیری برایتان پیامک می‌شود. وضعیت سفارش را در صفحه «سفارش‌های من» هم می‌توانید ببینید.
```

The same questions can be sent to `POST /chat`; the [offline demo scenario](demo-scenario.md) has copy-ready PowerShell requests.

## Finish

Press `Ctrl+C` in the demo terminal and close it. The empty `UNANSWERED_LOG` setting prevents the demo from writing an unanswered-question log. All example questions and answers are fictional.
