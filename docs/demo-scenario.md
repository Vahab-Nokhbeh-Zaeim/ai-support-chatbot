# Chatbot demo scenario

This walkthrough uses fictional store questions and the local FAQ. It works without an API key, so the app stays in offline mode and does not send questions to an LLM provider.

## Start the app offline

In PowerShell, leave `OPENAI_API_KEY` empty and turn off unanswered-question logging for this demo, then start the app:

```powershell
$env:OPENAI_API_KEY = ""
$env:UNANSWERED_LOG = ""
python -m uvicorn app.main:app --reload
```

These settings apply only to this PowerShell window. The app stays offline and does not write demo questions to a local log file.

In a second terminal, check the current mode:

```powershell
Invoke-RestMethod "http://127.0.0.1:8000/health" | ConvertTo-Json -Compress
```

Expected response:

```json
{"status":"ok","mode":"offline"}
```

## Ask in English

```powershell
Invoke-RestMethod "http://127.0.0.1:8000/chat" -Method Post -ContentType "application/json" -Body '{"message":"How long does shipping take?","session_id":"demo-en"}' | ConvertTo-Json -Depth 4
```

Expected response:

```json
{
  "answer": "Orders inside Iran are delivered in 2 to 4 business days. Express delivery in Tehran takes 24 hours.",
  "sources": ["How long does shipping take?"],
  "mode": "offline"
}
```

## Ask in Persian

```powershell
Invoke-RestMethod "http://127.0.0.1:8000/chat" -Method Post -ContentType "application/json" -Body '{"message":"چطور سفارشم را پیگیری کنم؟","session_id":"demo-fa"}' | ConvertTo-Json -Depth 4
```

Expected response:

```json
{
  "answer": "بعد از ارسال سفارش، کد رهگیری برایتان پیامک می‌شود. وضعیت سفارش را در صفحه «سفارش‌های من» هم می‌توانید ببینید.",
  "sources": ["چطور سفارشم را پیگیری کنم؟"],
  "mode": "offline"
}
```

The sample answers are fictional and come from `data/faq.json`. Replace them with policies approved by the store owner before using the chatbot with customers. For an LLM-backed run, configure `OPENAI_API_KEY`; the retrieved FAQ is then sent as context and the generated answer may be phrased differently.
