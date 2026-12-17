# DeutschSpin 2.1 — English AI Tutor

A spin-based German-learning app with English instruction and German practice. Off the Cuff: 3 minutes of vocabulary study and 2 minutes of sentence production. Deep Search: 30 minutes of grammar study, a 12-question quiz, immediate explanations, and optional 15/30/45-minute review sessions. Includes 60 built-in words, 12 grammar topics and 144 base grammar items with four test variants each. AI generates additional lessons, fresh quizzes and personalized answer feedback when enabled.

## Static deployment (existing GitHub Pages)
The root index.html continues working without a backend, including the English built-in lessons, quizzes, timers and local history. AI controls are unavailable on GitHub Pages. Keep root index.html and public/index.html identical when editing the frontend.

## Full AI deployment (Vercel)
Import atakan885/deutschspin as a separate Next.js project. Set Production environment variables OPENAI_API_KEY and DEUTSCHSPIN_ACCESS_CODE (a strong unique access code). OPENAI_MODEL is optional; the default is gpt-6.1-terra, also used in Hot Seat. Use a model your API project supports. Redeploy after environment changes. Enable AI tutor in the app and enter the access code, never the API key. API usage is billed separately. Set provider spending controls. The access code is required by the server, and a lightweight per-instance throttle is not a distributed usage quota.

## Local development
Requires Node 22. Run npm install, copy .env.example to .env.local, set credentials, run npm run dev. The server uses the OpenAI Responses API via /api/openai, with streamed JSON responses and store:false. Never commit actual API keys.

## Privacy and history
Learning history stays in browser localStorage. AI requests send the target, relevant previous mistakes, quiz prompts and/or submitted answers to OpenAI only when the AI tutor is enabled. Provider retention policies can still apply. The AI access code is held in memory, not localStorage. The built-in app works if the API is unavailable. No account or database. AI-generated explanations and grading can be imperfect. The offline quiz score is deterministic, and AI can accept valid alternate wording on free-response items.

GitHub Pages and Vercel have different browser origins. To transfer earlier history, use Daily report > Export all history on the old site (or export an individual day), then Import history on the new site. Existing completed records are migrated to English where matched to the built-in content; a legacy unfinished quiz may need to restart. Imported record IDs are deduplicated.

This is an MVP. The JavaScript and built-in quiz generation were checked programmatically; verify a real deployment and live API calls with your credentials.

## Content library
Open **+ Content library**. Search and study all existing entries directly, or choose Vocabulary / Grammar topic, enter a target and optionally choose a CEFR level and vocabulary theme. Exact matches and known aliases are checked locally; OpenAI also checks the catalog for equivalent entries. If new, it generates a complete saved lesson and a 12-question quiz for grammar. Validated additions enter the same level/theme-filtered Spin pools immediately. Generated content is saved in browser localStorage under deutschspin.library.v1, not a shared database or the GitHub source. New generation requires AI access; saved content works offline. A saved grammar quiz is reused only when fresh AI generation is unavailable or the initial saved quiz has not yet been attempted. Use Export/Import additions for backup and transfer; import skips exact duplicate and invalid entries. AI equivalence detection and generated content are imperfect. Limit: 250 personal additions per browser, subject to storage capacity. No new environment variables required.
