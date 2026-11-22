# Aurora Telegram AI infrastructure upgrade

## Goal
Complete the previously requested Telegram-only infrastructure upgrade without rebuilding the app, losing stored user data, or adding paid services. Preserve the existing Gemini → Groq → OpenRouter free-model order and use the already-configured provider keys.

## Work
1. Replace Telegram's remaining Lovable-credit AI calls with server-side provider helpers: tool selection and live research, natural-language actions, memory extraction/retrieval/embeddings, photo understanding, voice-note transcription and spoken replies, and proactive check-in wording. Keep Firecrawl as the primary live search source with the existing fallback, and preserve deterministic reminder delivery when every model is unavailable.
2. Extend the current conversation and memory records additively for episodic evidence, atomic facts, projects/scenarios, core preferences, active work, provenance, deduplication, and contradiction/supersession. Keep each user's records isolated. Support natural-language save, search, edit, and delete; make deletes propagate to derived summaries and search indexes. Re-index existing facts in bounded, restart-safe batches.
3. Add protected capability-level health reporting that reveals statuses and safe error categories only, never credentials. Preserve working Telegram behavior and the current scheduler; do not change web presentation or add third-party services.
4. Add and run tests for fallback order and provider outages, memory provenance/deduplication/deletion/isolation, reminder delivery without AI, and safe error reporting. Run live web and voice checks only where the configured providers and Telegram delivery path permit; distinguish verified results from blocked checks.
5. Deploy only the changed database migration and Edge Functions, then update the roadmap and provide the requested concise engineering report.

## Technical approach
- Use the existing server-side Gemini, Groq, OpenRouter, and Firecrawl secrets; no secrets in client code or logs.
- Keep schema changes additive and apply them through the Lovable Database migration tool with explicit grants, RLS, and service-role access.
- Reuse the existing Telegram webhook, memory tables, tool registry, and timed sender rather than replacing them.
- Bound and checkpoint any memory re-indexing work so restarts, provider failures, or retries cannot duplicate or silently skip progress.