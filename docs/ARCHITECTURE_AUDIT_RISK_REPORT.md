# Architecture Audit & Risk Report

**Project:** next-netlify-platform-starter  
**Audit date:** 2026-06-25  
**Branch:** `cursor/architecture-audit-risk-report-99e3`  
**Base commit:** `29734af` (`main`, unchanged since 2026-06-18 audit)  
**Auditor:** Cursor Cloud Agent (scheduled cron `0 4 * * *`)

---

## Executive Summary

This repository is a **Netlify + Next.js 15 App Router demo/starter** — not a production SaaS. It showcases Netlify primitives (Blobs, Edge Functions, Image CDN, Forms, on-demand revalidation) with minimal application logic and **no authentication, database, tests, or CI/CD**.

| Metric | Status |
|--------|--------|
| `npm run build` | ✅ Pass |
| `npm run lint` | ✅ Pass (0 warnings) |
| `npm audit` | ❌ 16 vulnerabilities (1 critical, 10 high, 5 moderate) |
| Test coverage | ❌ None |
| CI/CD | ❌ None |
| AuthN / AuthZ | ❌ None |

**Overall risk posture: MEDIUM-HIGH** for a public demo deployment; **HIGH** if forked into production without hardening.

### Top 5 Risks (action required before production use)

| # | Risk | Severity | Effort |
|---|------|----------|--------|
| 1 | `next@15.1.6` has **critical** CVEs (RCE, cache poisoning, SSRF, XSS) | 🔴 Critical | Low — bump to ≥15.5.19 |
| 2 | Unauthenticated Server Actions (blob upload/list/get, cache revalidation) | 🔴 High | Medium |
| 3 | No blob input validation or sanitization | 🔴 High | Medium |
| 4 | Zero automated tests and no CI pipeline | 🟠 High | Medium |
| 5 | 15 additional transitive dependency vulnerabilities | 🟠 High | Low–Medium |

---

## System Architecture

```mermaid
flowchart TB
    subgraph Client
        Browser[Browser / React Client Components]
    end

    subgraph Netlify
        Edge[Edge Function<br/>/edge geo-rewrite]
        Fn[Serverless Functions<br/>Route Handlers + Server Actions]
        Blobs[(Netlify Blob Store<br/>shapes)]
        CDN[Netlify Image CDN]
        Forms[Netlify Forms<br/>/__forms.html]
    end

    subgraph External
        Wiki[Wikipedia REST API]
    end

    Browser -->|SSR / RSC| Fn
    Browser -->|fetch /quotes/random| Fn
    Browser -->|Server Actions| Fn
    Browser -->|POST feedback| Forms
    Browser -->|/.netlify/images| CDN
    Browser -->|/edge| Edge
    Fn --> Blobs
    Fn --> Wiki
    Edge -->|rewrite AU/non-AU| Browser
```

### Technology Stack

| Layer | Technology | Version |
|-------|-----------|---------|
| Framework | Next.js (App Router) | 15.1.6 |
| UI | React | 18.3.1 |
| Styling | Tailwind CSS + daisyUI | 3.4.x / 4.12.x |
| Hosting | Netlify (Next Runtime v5) | — |
| Storage | @netlify/blobs | ^8.1.0 |
| Language | JavaScript (no TypeScript) | — |

### Route Inventory

| Route | Type | Data / Side Effects |
|-------|------|---------------------|
| `/` | Static + client fetch | `process.env.CONTEXT`, `/quotes/random` |
| `/blobs` | Static shell + Server Actions | Netlify Blob read/write |
| `/quotes/random` | Dynamic Route Handler | Reads `data/quotes.json` |
| `/revalidation` | Server Component + inline Server Action | Wikipedia fetch, `revalidateTag` |
| `/edge` | Edge Function rewrite | Geo-based redirect |
| `/edge/australia`, `/edge/not-australia` | Static | — |
| `/image-cdn` | Static | Netlify Image CDN |
| `/classics` | Static + client form | Netlify Forms POST |

### Source Layout

- **18** files under `app/` (pages, route handlers, server actions, blob UI)
- **11** files under `components/`
- **1** edge function (`netlify/edge-functions/rewrite.js`)
- **0** middleware, **0** test files, **0** CI configs

---

## Risk Register

### 🔴 Critical

#### C-01: Next.js critical security advisories

- **Package:** `next@15.1.6`
- **npm audit severity:** Critical (affects versions 9.3.4-canary.0 through 16.3.0-canary.5)
- **Representative advisories:**
  - [GHSA-9qr9-h5gf-34mp](https://github.com/advisories/GHSA-9qr9-h5gf-34mp) — RCE in React flight protocol
  - [GHSA-67rr-84xm-4c7r](https://github.com/advisories/GHSA-67rr-84xm-4c7r) — DoS via cache poisoning
  - [GHSA-g5qg-72qw-gw5v](https://github.com/advisories/GHSA-g5qg-72qw-gw5v) — Cache key confusion in Image Optimization API
  - [GHSA-xv57-4mr9-wg8v](https://github.com/advisories/GHSA-xv57-4mr9-wg8v) — Content injection in Image Optimization
  - [GHSA-4342-x723-ch2f](https://github.com/advisories/GHSA-4342-x723-ch2f) — SSRF via improper middleware redirect handling
  - [GHSA-w37m-7fhw-fmv9](https://github.com/advisories/GHSA-w37m-7fhw-fmv9) — Server Actions source code exposure
  - [GHSA-f82v-jwr5-mffw](https://github.com/advisories/GHSA-f82v-jwr5-mffw) — Authorization bypass in middleware
  - [GHSA-ffhc-5mcf-pf4q](https://github.com/advisories/GHSA-ffhc-5mcf-pf4q) — XSS via CSP nonces in App Router
- **Impact:** Remote code execution, cache poisoning, image API abuse, SSRF, and denial-of-service on deployed instances; dev-server origin bypass in local development.
- **Remediation:** Upgrade `next` and `eslint-config-next` to **≥15.5.19** (latest stable in the 15.x line). Run `npm audit fix` for transitive deps.

---

### 🔴 High

#### H-01: Unauthenticated Server Actions

**Files:** `app/blobs/actions.js`, `app/revalidation/page.jsx`

All server mutations are callable by any anonymous client:

```10:16:app/blobs/actions.js
export async function uploadShapeAction({ parameters }) {
    if (uploadDisabled) throw new Error('Sorry, uploads are disabled');

    const key = parameters.name;
    await store().setJSON(key, parameters);
    console.log('Stored shape with parameters:', parameters, 'to key:', key);
}
```

```41:44:app/revalidation/page.jsx
    async function revalidateWiki() {
        'use server';
        revalidateTag(tagName);
    }
```

- **Impact:** Blob store pollution, unbounded storage costs, cache stampede via repeated `revalidateTag` calls.
- **Remediation:** Add authentication (Netlify Identity, Auth0, Clerk, etc.), signed action tokens, or move mutations behind authenticated API routes with rate limiting.

#### H-02: No blob input sanitization

The codebase explicitly acknowledges this gap:

```9:9:app/blobs/actions.js
// Always be sanitizing data in real sites!
```

- **Attack vectors:**
  - Arbitrary JSON stored under client-controlled keys (`parameters.name`)
  - Stored data re-rendered as SVG paths and JSON in the DOM (`app/blobs/list.jsx`, `app/blobs/renderer.jsx`)
  - Key enumeration via `listShapesAction()`
- **Impact:** Data integrity loss, potential stored XSS if SVG/path fields are attacker-controlled, blob store exhaustion.
- **Remediation:** Schema-validate with Zod; whitelist allowed fields; sanitize SVG paths; enforce server-generated keys; cap blob count/size.

#### H-03: Upload disable flag is bypassable

```37:37:utils.js
export const uploadDisabled = process.env.NEXT_PUBLIC_DISABLE_UPLOADS?.toLowerCase() === "true";
```

- `NEXT_PUBLIC_*` vars are exposed to the browser; the UI disables the button client-side only.
- Server action `uploadShapeAction` only checks the same env var server-side — a direct Server Action POST bypasses the UI entirely when uploads are "enabled."
- **Remediation:** Use server-only env vars; add auth regardless of feature flags.

#### H-04: No automated tests

- No unit, integration, or E2E tests.
- No test runner configured in `package.json`.
- **Impact:** Regressions in Server Actions, edge routing, and blob flows go undetected.
- **Remediation:** Add Vitest/Jest for actions and utilities; Playwright for critical user flows.

#### H-05: No CI/CD pipeline

- No `.github/workflows/`, `.gitlab-ci.yml`, or Netlify build plugins for lint/test/audit gates.
- **Impact:** Broken builds and vulnerable deps can reach production silently.
- **Remediation:** Add pipeline: `npm ci` → `npm run lint` → `npm run build` → `npm audit --audit-level=high`.

#### H-06: Transitive dependency vulnerabilities (15 non-critical)

| Package | Severity | Count | Fix |
|---------|----------|-------|-----|
| minimatch / @typescript-eslint/* | High | 6 | `npm audit fix` + eslint-config-next bump |
| cross-spawn, flatted, glob, picomatch | High | 4 | `npm audit fix` |
| ajv, brace-expansion, js-yaml, postcss, yaml | Moderate | 5 | `npm audit fix` |

Most affect **dev-time tooling** (ESLint/typescript-eslint), not runtime — but should still be resolved to keep supply chain clean.

---

### 🟠 Medium

#### M-01: No security headers or middleware

- No `middleware.js`, no `headers()` in `next.config.js`, no CSP, HSTS, X-Frame-Options, or Referrer-Policy.
- **Remediation:** Add Next.js middleware or `netlify.toml` `[[headers]]` block.

#### M-02: External API calls without resilience

```58:61:app/revalidation/page.jsx
    const randomWiki = await fetch(randomWikiUrl, {
        next: { revalidate: revalidateTTL, tags: [tagName] }
    });
```

- No timeout, retry, or error boundary — Wikipedia downtime crashes the page.
- **Remediation:** `try/catch`, fallback UI, `AbortSignal.timeout()`, circuit breaker for production.

#### M-03: Markdown rendering without HTML sanitization

`components/markdown.jsx` uses `markdown-to-jsx` with no `disableParsingRawHTML` or sanitization override. Currently safe because all markdown content is **static developer-authored strings** in page files. Risk emerges if content becomes user-generated or CMS-sourced.

#### M-04: No rate limiting

- `/quotes/random`, blob Server Actions, and revalidation form have no throttling.
- **Impact:** Abuse, cost amplification on Netlify function invocations and blob operations.
- **Remediation:** Netlify rate limiting, edge middleware, or upstream WAF rules.

#### M-05: README / package version drift

- README references "Next.js 14"; `package.json` pins `next@15.1.6`.
- **Impact:** Developer confusion, incorrect upgrade expectations.

#### M-06: No TypeScript

- Entire codebase is JavaScript with `jsconfig.json` only.
- **Impact:** Weaker compile-time safety for Server Action payloads and blob schemas.

#### M-07: Production `console.log` statements

- `app/blobs/actions.js:15`, `app/blobs/list.jsx:13` log blob keys and parameters.
- **Impact:** Information leakage in server logs; minor noise in observability.

---

### 🟢 Low / Informational

| ID | Finding | Notes |
|----|---------|-------|
| L-01 | No `.env.example` | `.gitignore` references `!.env.example` but file is absent |
| L-02 | ESLint 8.x | `eslint@8.57.1` is maintenance mode; consider ESLint 9 flat config |
| L-03 | Browserslist stale | Build warns `caniuse-lite is outdated` |
| L-04 | Renovate configured | `renovate.json` extends Netlify template — good, but critical next bump pending |
| L-05 | No observability | No structured logging, error tracking (Sentry), or APM |
| L-06 | Demo-appropriate design | Many findings are intentional for a platform starter template |

---

## Security Analysis Detail

### Authentication & Authorization

| Surface | Auth | Risk |
|---------|------|------|
| Server Actions (blobs) | None | Anyone can CRUD blob store |
| Server Action (revalidate) | None | Anyone can invalidate cache tags |
| Route Handler (`/quotes/random`) | None | Low — read-only static JSON |
| Netlify Forms | Netlify built-in spam filtering | Low for demo |
| Edge Function | None | Low — read-only geo redirect |

### Data Flow Risks

```mermaid
sequenceDiagram
    participant U as Unauthenticated User
    participant SA as uploadShapeAction
    participant BS as Blob Store

    U->>SA: POST { parameters: { name, colors, seed, ... } }
    SA->>SA: Check uploadDisabled env only
    SA->>BS: setJSON(parameters.name, parameters)
    Note over SA,BS: No schema validation, no auth, no size limits
```

### Secrets & Configuration

- No hardcoded secrets found in source.
- `.env*` correctly gitignored.
- `process.env.CONTEXT` and `NEXT_PUBLIC_DISABLE_UPLOADS` are the only env vars referenced.
- No secret scanning or pre-commit hooks configured.

---

## Build & Deploy

### `netlify.toml`

```toml
[build]
  publish = ".next"
  command = "npm run build"
```

- Minimal config — relies on Netlify Next Runtime defaults.
- No custom headers, redirects, or environment variable documentation.
- Edge function auto-discovered from `netlify/edge-functions/`.

### Build Output (2026-06-25)

```
Route (app)                              Size     First Load JS
┌ ○ /                                    691 B           110 kB
├ ○ /blobs                               2.69 kB         115 kB
├ ƒ /quotes/random                       142 B           105 kB
└ ○ /revalidation                        338 B           106 kB
```

- 11 static pages generated; 1 dynamic route handler.
- First Load JS ~105–119 kB — reasonable for a demo.

---

## Recommendations (Prioritized)

### Immediate (before any production fork)

1. **Upgrade Next.js** to ≥15.5.19 and run `npm audit fix`
2. **Add authentication** to all Server Actions and mutation endpoints
3. **Validate blob payloads** with a strict schema (Zod); server-generate keys
4. **Add CI** with lint, build, and audit gates

### Short-term

5. Add security headers (CSP, HSTS, X-Frame-Options) via middleware or `netlify.toml`
6. Add rate limiting on Server Actions and API routes
7. Add error boundaries and timeouts for external API calls (Wikipedia)
8. Create `.env.example` documenting required variables
9. Add basic E2E tests for blob upload flow and edge routing

### Medium-term

10. Migrate to TypeScript for Server Action contracts and blob schemas
11. Add structured logging and error tracking (Sentry, Netlify Log Drains)
12. Update README to reflect Next.js 15
13. Remove or gate `console.log` in server code

---

## Appendix

### Commands Run

```bash
npm ci          # 422 packages, 16 vulnerabilities
npm run build   # ✅ success
npm run lint    # ✅ 0 warnings
npm audit       # 1 critical, 10 high, 5 moderate
```

### Dependency Tree (direct)

| Package | Purpose |
|---------|---------|
| next | Framework |
| react / react-dom | UI |
| @netlify/blobs | Object storage |
| blobshape | SVG blob generation |
| bright | Syntax highlighting |
| markdown-to-jsx | Markdown rendering |
| unique-names-generator | Blob naming |

### Change Since Last Audit (2026-06-22)

| Item | Delta |
|------|-------|
| `main` commit | Unchanged (`29734af`) |
| Vulnerability count | Unchanged (16) |
| Build / lint | Still passing |
| New risks | None identified |
| Resolved risks | None |

---

*This report is generated automatically by the Cursor Cloud Agent architecture audit automation. It reflects the repository state at audit time and should be reviewed by a human before acting on findings.*
