# Next release notes — draft

**Status:** Draft for review. No release version or date has been set.

## Current capabilities

- Bilingual Persian and English chat page and FAQ matching.
- Local TF-IDF retrieval with Persian text normalization.
- Offline answers from the local FAQ when `OPENAI_API_KEY` is unset; this mode makes no LLM provider request.
- Optional OpenAI-compatible chat completions when a key is configured. Retrieved FAQ context and recent messages are included in the request, and the response identifies the FAQ questions used as sources.
- Bounded in-memory conversation history with a session reset endpoint.
- A local unanswered-question log and a summary endpoint that groups similar questions.
- Health and interactive API documentation endpoints.

## Follow-up work before a broader public release

- Replace the fictional FAQ and policies with content reviewed by the business that will use the chatbot.
- Add authentication, authorization, and request limits for chat, session reset, and unanswered-question reporting before exposing the API to untrusted users. Those endpoints do not currently require a login.
- Decide how long unanswered question text should be retained, who may view it, and how it can be deleted. The log can contain personal information and currently has no automatic retention policy.
- Decide whether conversation history should remain temporary in memory or be stored with an explicit privacy and retention policy. It currently disappears when the process restarts.
- Document and review the user-facing disclosure for sending questions, retrieved FAQ text, and recent messages to an external provider in LLM mode.
- Add production deployment monitoring and verify provider error handling and operational limits for the chosen host.

These are follow-up items, not promises for a scheduled release. The current sample project is not configured as a production customer-support service.
