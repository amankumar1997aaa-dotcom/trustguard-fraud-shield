# TrustGuard implementation plan

## Product and implementation approach

TrustGuard will be a public, mobile-first Next.js application for scam checking and immediate safety guidance in India. The app is advisory, never claims certainty, keeps analysis usable without Gemini, and uses the managed MySQL-compatible database for redacted anonymous scam reports with a process-local in-memory fallback. No authentication gate will be added.

The central module is `src/lib/detect/`: it normalizes English, Hindi/Hinglish and obfuscated text while retaining source offsets; extracts suspicious entities; evaluates weighted behavioural signals and combo floors; applies conservative legitimate-alert dampeners; infers one plain-language scam category; and returns exact source spans for highlighting. The same detector powers the Check screen, call transcript/chips, the practice scorecard and server-side Gemini context. Golden tests are the guardrail for both safe and scam examples.

Server routes will validate inputs with Zod, rate-limit expensive operations, keep Gemini credentials server-side, redact PII before report persistence, and expose `/api/health`, analyze and report/statistics endpoints. Gemini will use the official `@google/genai` SDK with JSON response schema and Zod validation, timeout/retry/fallback behavior, and a clear no-key path that returns the local result rather than an error. The final score is monotonic upward except for the explicitly allowed high-confidence legitimate exception when no local combo floor above 64 applies.

The interface will provide `/check`, `/call`, `/practice`, `/safeword`, `/radar`, and `/about`, plus a landing page and a floating panic flow. Browser speech is optional and falls back to a pasteable transcript. All sensitive actions are plain-language, low-friction and accessible; elder mode is remembered and enlarges/high-contrasts the interface. Charts will be lightweight accessible SVG/CSS rather than a heavyweight charting dependency.

## Project structure

- `src/app/`: App Router pages, layout, metadata, favicon, styles and JSON API routes.
- `src/components/`: responsive navigation, risk/result cards, highlighting, gauge, panic flow, elder controls, charts and reusable accessibility components.
- `src/lib/detect/`: shared normalization, entities, behavior signals, scoring, scam-type inference and local result contracts.
- `src/lib/ai/`: server-only Gemini schema, prompt, timeout/retry/fallback orchestration, validated response merge.
- `src/lib/reports/`: PII redaction, rate limiting, MySQL persistence, in-memory fallback and sample radar dataset.
- `tests/` and `vitest.config.ts`: golden JSON fixtures and local engine evaluation by scam type.
- `public/`: route manifest, app icons and static assets.
- Root configuration: pinned package manager/lockfile, `.env.example`, `Dockerfile`, `README.md`, `TODO.md`, and this plan.

## Design

- **Design Movement:** Calm civic-safety instrument panel, with the reassurance of a trusted public-service desk and the precision of a modern mobile utility.
- **Core Principles:** Reassure before instructing; show the evidence in plain words; make the safest next action unmistakable; never punish a cautious user.
- **Color Philosophy:** Deep navy `#0F1A2B` provides a steady, non-alarming base; warm gold `#F4B63D` signals attention without panic; accessible green and red distinguish safe guidance from urgent danger, with amber reserved for uncertainty.
- **Layout Paradigm:** A one-column mobile-first flow that grows into a compact split workspace on wide screens; primary actions stay thumb-reachable and every safety step can stand alone.
- **Signature Elements:** A shield/checkmark identity; a softly animated radial risk gauge; highlighted quoted phrases paired with short explanations.
- **Interaction Philosophy:** Immediate local feedback, optional deeper review, large forgiving controls, cancellable stale requests, and explicit calm next steps.
- **Animation:** Restrained gauge sweep, short card transitions and safe-result celebration; disable or reduce all nonessential motion when `prefers-reduced-motion` is set.
- **Typography System:** High-legibility sans-serif system stack, clear sentence-case headings, generous line-height, and a distinct numeric score style; elder mode raises body text to at least 22px.
- **Brand Essence:** A clear, practical AI guard for Indian families facing rushed calls and messages; personality: calm, protective, plain-spoken.
- **Brand Voice:** Short, kind instructions that reduce urgency. Examples: “Pause. A real bank won’t ask for your PIN.” and “Hang up first. Verify using a number you already trust.”
- **Wordmark & Logo:** TrustGuard wordmark paired with a custom inline shield and checkmark SVG, reused for the favicon.
- **Signature Brand Color:** Warm signal gold `#F4B63D`.

## Dependencies, data and deployment

Use Next.js App Router, React, TypeScript, Tailwind CSS, Framer Motion, Zod, Vitest, `@google/genai`, and a MySQL driver/pool. Pin the package manager, lockfile, and reviewed lifecycle policy before install. Use the managed `DATABASE_URL` at runtime, short idle pool settings, additive idempotent schema preparation, and graceful in-memory fallback. The app remains functional if Gemini credentials are absent; provide `.env.example` and configure private values only through protected environment inputs.

The server listens on `PORT` (default 3000), serves a non-authenticated `/api/health`, and is packaged with a Dockerfile. Record the real build/deploy contract, development command, and route manifest before starting Preview. Add no browser-visible Gemini key. Save the finished work as a canonical checkpoint, prepare the requested public GitHub repository workflow, and use the platform publication flow only after the tested implementation is ready; public visibility is confirmed through the platform’s publication result flow.


## Verified Gemini defaults

Use `gemini-3.8-flash` as the default model and `gemini-3.5-flash-lite` as the configured fallback, both overridable by environment variables. Google’s official model card identifies `gemini-3.8-flash` as a stable model and lists image input and structured outputs; the Flash-Lite card lists a stable low-latency multimodal model. The Google GenAI SDK is the current unified SDK, and its official guides document schema-constrained JSON generation. Sources: [Gemini 3.8 Flash](https://ai.google.dev/gemini-api/docs/models/gemini-3.8-flash), [Gemini 3.5 Flash-Lite](https://ai.google.dev/gemini-api/docs/models/gemini-3.5-flash-lite), [Structured outputs](https://ai.google.dev/gemini-api/docs/structured-output), [SDK migration guide](https://ai.google.dev/gemini-api/docs/migrate).
