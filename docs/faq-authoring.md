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
