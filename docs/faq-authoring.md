# FAQ authoring guide

The FAQ is a JSON array. Each item must have a `question` and an `answer`, both written as strings:

```json
[
  {
    "question": "How long does shipping take?",
    "answer": "Orders inside Iran are delivered in 2 to 4 business days."
  },
  {
    "question": "ارسال سفارش چقدر طول می‌کشد؟",
    "answer": "سفارش‌های داخل ایران ظرف ۲ تا ۴ روز کاری ارسال می‌شوند."
  }
]
```

## Persian and English examples

The included `data/faq.json` contains the following fictional shipping policy in both languages:

| Language | Example question | FAQ answer |
|---|---|---|
| English | `How long does shipping take?` | Orders inside Iran are delivered in 2 to 4 business days. Express delivery in Tehran takes 24 hours. |
| فارسی | `ارسال سفارش چقدر طول می‌کشد؟` | سفارش‌های داخل ایران ظرف ۲ تا ۴ روز کاری ارسال می‌شوند. ارسال اکسپرس در تهران ۲۴ ساعته است. |

These are sample policies only. Replace them with information approved by the store owner before using the chatbot with customers.

## What offline mode returns

When `OPENAI_API_KEY` is unset or empty, the service stays in `offline` mode and does not call an LLM provider. It searches the local FAQ and returns the answer from the best matching entry, along with that entry's question in `sources`. For example, asking `How long does shipping take?` returns the English answer above. A Persian question such as `ارسال سفارش چقدر طول می‌کشد؟` returns the Persian answer above.

If the search finds no matching FAQ entry, offline mode returns a fixed fallback in the language of the question. When an LLM is configured, the retrieved FAQ entries are sent as context and the model writes the reply; it may rephrase the answer. In both modes, check `sources` to see which FAQ questions were retrieved.

## Writing useful entries

- Add one clear question and a direct, complete answer for each topic.
- Include common ways people ask the same thing as separate questions with the same answer.
- Write Persian and English entries in their natural language. Persian Arabic-keyboard letters, digits, and common endings are normalized during search.
- Keep answers accurate and specific. The sample FAQ is fictional; replace its policies with approved information before using the app for a real store.
- Do not put customer names, order numbers, passwords, payment details, or other private information in the FAQ.

## Editing and checking

1. Edit the JSON file selected by `FAQ_PATH` (by default, `data/faq.json`). Keep the outer value as a list and quote text with JSON double quotes.
2. Save the file as UTF-8. Invalid JSON or an item missing either field prevents the knowledge base from loading.
3. Restart the app after editing. The knowledge base is loaded when the service is created.
4. Ask a few likely questions in Persian and English. Check that the returned `sources` contain the expected FAQ questions and that the answer matches the entry.
5. Try one question the FAQ does not cover. The app should use its fallback, and—unless `UNANSWERED_LOG` is disabled—record the question locally for review.

When reviewing `GET /unanswered`, group repeated requests into FAQ topics, confirm the answer with the store owner, and add only information that is safe to share with customers.
