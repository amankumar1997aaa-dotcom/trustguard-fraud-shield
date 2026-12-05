# TrustGuard — Fraud Shield

“Spot it. Stop it. Before it costs anything.” TrustGuard is a mobile-first Indian scam-safety app for checking suspicious messages and getting calm next steps. It is an advisory tool, not a guarantee that any message or call is safe.

## Two stages covered

1. **Spot it:** a local detector looks for pressure, fear, secrecy, credential requests, payment demands, suspicious links, remote-access apps and other behavioural signals. The local check works without an API key.
2. **Stop it:** users get plain-language actions, 1930/cybercrime.gov.in guidance, a panic flow, family safe-word guidance and practice scenarios.

## Features

Message checking, live call transcript/paste entry, practice scenarios, family safe-word, anonymous sample radar, panic guidance, elder-friendly layout, India-specific reporting guidance and `/api/health`. Gemini is optional and remains server-side.

## Architecture

```mermaid
flowchart LR
 U[Mobile-first UI] --> D[Shared local detector]
 D --> C[Check / Call / Practice]
 C --> A[Validated API]
 A --> G[Gemini structured analysis]
 A --> R[Redacted anonymous reports]
 R --> DB[(Managed DB or memory fallback)]
```

## Detection

The detector normalizes obfuscation and common Hinglish phrases, covers selected tested Hindi/Devanagari scam language, scores behavioural signals with combo floors, and emits quote offsets for highlighted evidence. Golden cases are evaluated from `tests/golden.json` with Vitest. A local result is available before any optional AI call.

## Gemini

The server uses the official `@google/genai` SDK. Defaults are `gemini-3.8-flash` and `gemini-3.5-flash-lite`, based on Google’s current model cards. Configure `GEMINI_API_KEY` only as a server secret. Screenshots can be passed to Gemini for OCR and analysis when that server integration is configured. [Model docs](https://ai.google.dev/gemini-api/docs/models/gemini-3.8-flash) · [SDK docs](https://googleapis.github.io/js-genai/).

## Setup

```bash
corepack enable
pnpm install
cp .env.example .env.local
pnpm dev
```

`DATABASE_URL` is supplied by the managed database in the hosted environment. Without it, reports use in-memory fallback. Gemini credentials are optional for the local detector.

## Demo script (2 minutes)

Open **Check a message**, paste “Your KYC will expire today. Share OTP now or your account will be blocked,” review the score and highlighted phrases, then open **I’m being scammed** and follow the next steps. Visit **Practice** and **Family Safe-Word** to see preventive workflows.

## Limitations and future work

Speech recognition availability depends on the browser; Chrome can send speech to its recognition service. No audio is stored. The local detector is heuristic, and all results need independent verification. Future work: multilingual OCR, regional-language tests, persistent rate limits, richer report aggregation and independently audited detection accuracy.

## Commands

```bash
pnpm dev
pnpm test
pnpm eval
pnpm lint
pnpm build
# Redeploy: save a checkpoint on main, then use the project Publish action.
```
