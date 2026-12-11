# JevSlop — Product Specification

## 1. Goal and Scope

JevSlop accepts a public `note.com` article URL, extracts the visible title and article body automatically, evaluates writing-quality signals with TypeSafe Jev, and presents a reproducible **AI Slop Score (0–100)** alongside the underlying dimensions and uncertainty. Users bring their own TypeSafe API key (BYOK).

JevSlop must never claim to detect whether AI authored an article. It evaluates reader-facing characteristics associated with low-information, generic, repetitive, formulaic writing.

## 2. Core Flow

1. The user submits a public `https://note.com/<user>/n/<id>` URL.
2. The same-origin Cloudflare Pages Function (`/api/evaluate`) validates the URL and every redirect hop, then fetches the HTML (`<= 3 MiB`, `20 s` timeout).
3. Cheerio extracts the title, display metadata (author/date when present), and visible body from `.note-common-styles__textnote-body` (`>= 100` Unicode characters; unknown layouts fail closed).
4. One `@typesafe-ai/sdk` (`0.6.0`) `systemOne` call against pinned model `jev-1.13.0` (`60 s` timeout, retries and logging disabled) evaluates eight atomic detail `Score` questions plus one whole-article `Score` and one whole-article `choice` against `{ title, body }`.
5. Application code deterministically normalizes each 0–4 SDK `Score` to 0–100 (`score * 25`) without renormalizing or altering Jev's returned values, and validates SDK two-decimal rounding bounds (probability sum `1.0 ± 0.025`, weighted expectation vs. score `± 0.055`).
6. The UI displays Jev's `AI Slop` / `Not AI Slop` `choice` and overall `AI Slop Score` (shown to one decimal place while retaining full internal precision). Expanding **Details** reveals the eight per-axis scores, probability distributions, confidence/metadata, article length, and latency.
7. Tab-memory comparison history allows deleting individual entries, clearing the session, and downloading CSV or JSON metadata/score exports (excluding article bodies and API keys).

## 3. Blind Input Contract

Source metadata can bias judgment. Keep URL, author, account handle, publication date, experiment group, and user labels outside the Jev `state`.

- Jev receives `{ title, body }` only (`overall-v1-title-body`, authorized 2026-09-18 prior to initial evaluation).
- Do not rewrite inherent author/topic references inside the title or body, and do not translate articles before evaluation.
- Attach URL, author, date, and experiment labels to local UI metadata only after Jev returns.

## 4. Frozen Detail Dimensions

Each dimension is evaluated as an atomic ordered five-level Jev `Score` question (`0..4` in zero-based SDK indexing, mapped to rubric levels `1..5` below). Do not change the semantic meaning, count, order, or polarity of these rubrics without an explicit user request.

### Positive Dimensions — Higher Is Better

**informationDensity** — substantive information relative to length
1. Very little substantive information; mostly filler.
2. Low information density.
3. Moderate information density.
4. High information density.
5. Exceptionally dense while still readable.

**specificity** — concrete details rather than vague generalities
1. Almost entirely vague or generic.
2. Mostly generic.
3. Mixed.
4. Mostly specific and concrete.
5. Highly specific, with concrete details or observations.

**personalEvidence** — firsthand experience, concrete observation, original evidence, or author-specific detail
1. None.
2. Very little.
3. Some.
4. Substantial.
5. Central to the article.

**coherence** — ideas develop logically rather than being connected by superficial transitions
1. Highly incoherent.
2. Often disconnected.
3. Adequate.
4. Coherent.
5. Exceptionally coherent.

### Negative Dimensions — Higher Is Worse

**redundancy** — repeating the same ideas without adding useful information
1. Almost no unnecessary repetition.
2. Minor repetition.
3. Some noticeable repetition.
4. Frequent repetition.
5. Extremely repetitive.

**genericness** — how interchangeable the prose is with generic writing on the same subject
1. Highly distinctive to this author and subject.
2. Mostly distinctive.
3. Mixed.
4. Mostly generic.
5. Extremely generic and interchangeable.

**templatePhrasing** — formulaic, predictable, stock phrasing/transitions
1. Almost none.
2. Occasional.
3. Moderate.
4. Frequent.
5. Dominates the writing.

**unnecessaryVerbosity** — text removable without losing useful information, reasoning, evidence, or voice
1. Almost none.
2. A small amount.
3. A moderate amount.
4. A large amount.
5. Most of the article could be substantially compressed.

## 5. Whole-Article Judgment

The primary `AI Slop Score` (`0–100`, `score * 25`) comes from a dedicated five-level whole-article `Score` question evaluating reader-facing impression across information density, generality, padding, formulaic phrasing, repetition, originality/observation, and reader takeaway. It must not query AI authorship and must not average or weight the eight detail dimensions; an isolated specific detail does not automatically offset a thin overall article.

A separate whole-article Jev `choice` question (`jev-overall-choice-v1`) uses these exact labels:

| Label | Meaning |
| --- | --- |
| `AI Slop` | The whole article reads as low-value, generic, padded, repetitive, formulaic, or superficially polished. |
| `Not AI Slop` | The whole article provides enough meaningful value, concrete thought, observation, evidence, or distinctive voice for its length. |

Label the numeric metric **AI Slop Score** or **Slop Score**—never "AI probability" or "AI-generated probability".

## 6. Uncertainty and Raw Evidence

Preserve the complete SDK answer payload for all eight detail `Score` questions and the overall `Score` and `choice` (raw score, probability distribution, exposed confidence/uncertainty fields, model/token metadata, and latency). Never fabricate an unexposed confidence metric; any derived statistic must be mathematically defined and explicitly labeled as derived.

## 7. Ingestion and Model Limits

- Accept only `https://note.com/<user>/n/<id>` URLs; reject other hosts, non-HTTPS schemes, cross-site requests, and oversized request bodies. Revalidate the host before every redirect hop to prevent SSRF.
- Parse `.note-common-styles__textnote-body` via Cheerio, stripping navigation, recommendations, comments, share chrome, scripts, and styles while preserving paragraph/heading order and normalizing whitespace.
- Do not bypass authentication, paywalls, private posts, or deleted articles.
- Respect official `jev-1.13.0` limits (`64k` tokens per request, `32k` tokens for `state` plus longest question) without character-to-token heuristics, silent truncation, or chunking; oversized articles fail closed without partial scores.

## 8. Session History, UI, and BYOK Boundaries

- **History and exports**: Store comparison entries (title, URL, optional experiment group, overall `choice` and `Score`, eight normalized scores, distributions/uncertainty, character count, latency, timestamp, and rubric metadata) in tab memory only—without `localStorage`, a database, or retained article bodies. CSV/JSON downloads exclude article bodies and keys.
- **UI**: Minimal start-page layout with centered **JevSlop** wordmark and rounded URL bar (Japanese default, English toggle, TypeSafe `#F386A1` accent with accessible rose contrast, responsive desktop/mobile layout, keyboard focus, and `prefers-reduced-motion` support).
- **BYOK**: Keep the user's TypeSafe key in memory and `sessionStorage` only; transmit it solely via the `Authorization` header to same-origin `/api/evaluate`, which forwards it only to `https://api.typesafe.ai`. Never configure a shared operator key.
- **Error handling and verification**: Surface actionable, secret-free errors for invalid URLs, inaccessible/short/oversized articles, missing keys, upstream TypeSafe errors, and unexpected response shapes. Maintain focused unit tests covering URL/redirect validation, HTML fixture extraction, score normalization and rounding bounds, blind `{ title, body }` state construction, and key-free storage/exports, verified alongside `npm run lint`, `npm run typecheck`, and `npm run build`.
