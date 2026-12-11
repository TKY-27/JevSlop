# Security and Privacy

JevSlop uses a Bring Your Own Key (BYOK) model: each user supplies their own TypeSafe API key in the browser, and no shared operator key is configured on the server.

## API Key Handling

- Entered via a password input that never renders a saved key back into the DOM.
- Held only in JavaScript memory and `sessionStorage` (cleared when the tab closes; never written to `localStorage`).
- Sent solely in an `Authorization` header to same-origin `POST /api/evaluate`, which forwards it only to `https://api.typesafe.ai` with SDK logging and retries disabled.
- Never placed in URLs, query strings, responses, history objects, CSV/JSON exports, or application logs.
- Rejects cross-site browser requests (`Origin` / `Sec-Fetch-Site`), non-`POST` methods, oversized bodies, and non-`note.com` URLs. Infrastructure processing is governed by Cloudflare's and TypeSafe's respective privacy policies.

## Content Security Policy

`public/_headers` enforces `default-src 'self'`, `connect-src 'self'`, `object-src 'none'`, `base-uri 'none'`, `frame-ancestors 'none'`, `form-action 'self'`, and blocks external script origins, `unsafe-eval`, and inline script attributes. Because Next.js static export embeds per-build identifiers in two inline React bootstrap/flight scripts and updates inline style attributes for UI motion, static headers allow inline script elements and style attributes while restricting stylesheet elements to `'self'`.

## Article Data and Rate Limiting

`/api/evaluate` fetches only public `https://note.com/<user>/n/<id>` pages, revalidates the host on every redirect hop, does not bypass paywalls or authentication, and sends only `{ title, body }` to TypeSafe. Comparison history lives in tab memory only, and exports omit article text.

For public deployments, configure Cloudflare rate limiting on `/api/evaluate`; `Origin` and `Sec-Fetch-Site` checks prevent cross-site browser invocation rather than enforcing quotas or user authentication.

## Reporting a Vulnerability

Do not open public issues containing API keys, private articles, or sensitive data. Report vulnerabilities privately to the repository maintainers via GitHub with a minimal secret-free reproduction.
