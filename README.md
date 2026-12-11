# JevSlop

English | [日本語](README.ja.md)

JevSlop evaluates public `note.com` articles with [TypeSafe Jev](https://typesafe.ai/), returning a whole-article writing-quality judgment (`AI Slop` / `Not AI Slop`), a continuous **AI Slop Score (0–100)**, and eight atomic detail signals. It measures reader-facing writing characteristics—not AI authorship.

## Overview

Paste a public `https://note.com/<user>/n/<article-id>` URL and choose **Analyze**. A same-origin Cloudflare Pages Function fetches the article, extracts its title and visible body, and submits a single `systemOne` request to TypeSafe Jev (`jev-1.13.0`).

- **Direct whole-article judgment**: The primary `AI Slop` / `Not AI Slop` label and `AI Slop Score` come directly from Jev's whole-article `choice` and five-level `Score` questions—not an average or weighted sum of the eight detail axes. A human-written article can score high, and well-edited AI-assisted prose can score low.
- **Eight detail axes**: Four positive dimensions (`informationDensity`, `specificity`, `personalEvidence`, `coherence`) and four negative dimensions (`redundancy`, `genericness`, `templatePhrasing`, `unnecessaryVerbosity`), each normalized to 0–100 (`score * 25`) with raw probability distributions, uncertainty metadata, and request latency.
- **Full-body blind evaluation**: Jev receives `{ title, body }` only—never the URL, author, date, or comparison group—and evaluates the full text without silent truncation or chunking.
- **Session-only comparison and export**: Compare multiple articles within the current tab and export numeric scores and metadata as CSV or JSON (article text and API keys are never exported).
- **Bilingual, accessible UI**: Japanese and English interface (auto-selected from browser locale on first visit) with keyboard navigation, `Escape`-to-close dialogs, `prefers-reduced-motion` support, and responsive layouts.

## Bring Your Own Key (BYOK)

Open **Settings** (top-right gear button) and enter your TypeSafe API key:

- Stored only in JavaScript memory and `sessionStorage` (never `localStorage`, URLs, exports, or source) and cleared when the tab closes.
- No shared operator key is used. Do not set `TYPESAFE_API_KEY` in Cloudflare Pages environment variables.

## Data Flow and Privacy

```text
Browser ── POST /api/evaluate (Authorization header) ──▶ Cloudflare Pages Function
                                                               │
                                         ┌─────────────────────┴─────────────────────┐
                                         ▼                                           ▼
                            GET public note.com HTML                  POST { title, body } + key
                                     note.com                               api.typesafe.ai
```

The Pages Function (`functions/api/evaluate.ts`) enforces same-origin `POST` requests, validates `note.com` hosts across every redirect hop, extracts `{ title, body }`, and forwards the `Authorization` header solely to `https://api.typesafe.ai` with SDK logging and automatic retries disabled. Neither the frontend nor the Function logs or persists API keys or article bodies. Infrastructure processing follows Cloudflare's and TypeSafe's respective policies; see [SECURITY.md](SECURITY.md).

## Development

Requires **Node.js 22.12+**.

```sh
npm install
npm run dev
```

`npm run dev` builds the static Next.js export and starts the local Cloudflare Pages Functions server at `http://localhost:8788`. Enter your TypeSafe API key in Settings (no `.env` file is required).

| Command | Description |
| --- | --- |
| `npm test` | Run unit and boundary tests |
| `npm run lint` | Run ESLint |
| `npm run typecheck` | Run TypeScript type checking |
| `npm run build` | Build the static export into `out/` |

See [SPEC.md](SPEC.md) for the frozen rubric and evaluation contract, and [EXPERIMENT.md](EXPERIMENT.md) for the blind evaluation protocol.

## Cloudflare Pages Deployment

Connect [`TKY-27/JevSlop`](https://github.com/TKY-27/JevSlop) to Cloudflare Pages:

| Setting | Value |
| --- | --- |
| Framework preset | Next.js (Static HTML Export) |
| Production branch | `main` |
| Build command | `npx next build` |
| Build output directory | `out` |
| Root directory | `/` |
| Environment variables | None |

Cloudflare Pages serves `out/` and automatically mounts `functions/api/evaluate.ts` at `/api/evaluate`. For public deployments, configure Cloudflare rate limiting on `/api/evaluate`; `Origin` and `Sec-Fetch-Site` checks protect request origin only, not quota or user identity.

## Limitations

Only public, free, full-text `note.com` articles with at least 100 Unicode characters (HTML up to 3 MiB) are supported. Paid, private, deleted, non-HTML, oversized, or unrecognized layouts fail closed. Images, audio, video, and embeds are not evaluated. TypeSafe token limits (`64k` total / `32k` per state + question), network conditions, and cross-language calibration differences affect results; confidence metrics are not a guarantee of ground truth.

## License

[MIT](LICENSE)
