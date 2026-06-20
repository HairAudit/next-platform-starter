# Architecture Audit & Risk Report

**Repository:** `next-netlify-platform-starter` (HairAudit/next-platform-starter)  
**Audit date:** 2026-06-20  
**Branch audited:** `main` @ `29734af`  
**Auditor:** Automated architecture audit (Cursor Cloud Agent, daily cron)

---

## Executive Summary

This repository is a **Netlify Next.js Platform Starter** — a small demo application (~42 tracked source/config files) that showcases Netlify primitives (Blobs, Edge Functions, Image CDN, Forms, ISR) on Next.js 15 App Router. It is **not a production SaaS**; it is a template/starter intended for learning and bootstrapping.

| Metric | Value |
|--------|-------|
| Overall risk posture | **Medium** (acceptable for a demo; **not production-ready**) |
| Critical findings | 1 (dependency — Next.js advisories) |
| High findings | 8 |
| Medium findings | 11 |
| Low / informational | 9 |
| Test coverage | 0% (no tests) |
| Dependency vulnerabilities | 16 (1 critical, 10 high, 5 moderate) |
| Build status | ✅ Pass (`npm run build`, 11 routes) |
| Lint status | ✅ Pass (`npm run lint`) |

**Delta since last audit (2026-06-18):** No application code changes on `main`. Risk posture is **unchanged**. Dependency vulnerabilities and missing production safeguards remain open.

**Top risks if deployed beyond a demo:**

1. Unauthenticated, publicly callable Server Actions (blob writes and cache invalidation).
2. No input validation or rate limiting on mutable endpoints.
3. Outdated Next.js (15.1.6) with 24+ known advisories; no automated dependency or security scanning in CI.
4. No authentication, authorization, observability, or incident response hooks.

**Recommendation:** Treat this codebase as a **reference implementation**, not a production foundation. Before any real user-facing deployment, address the High-severity items in the risk register and adopt the production-readiness checklist at the end of this report.

---

## System Overview

### Technology Stack

| Layer | Choice | Version |
|-------|--------|---------|
| Framework | Next.js (App Router) | 15.1.6 |
| UI | React | 18.3.1 |
| Language | JavaScript (no TypeScript) | — |
| Styling | Tailwind CSS + daisyUI | 3.4.x / 4.12.x |
| Hosting | Netlify (Next Runtime v5) | via `netlify.toml` |
| Storage | Netlify Blobs (`shapes` store) | `@netlify/blobs` ^8.1.0 |
| Linting | ESLint (`eslint-config-next`) | 15.1.6 |

### Architecture Diagram

```mermaid
flowchart TB
    subgraph Client["Browser"]
        UI[React Client Components]
    end

    subgraph Netlify["Netlify Platform"]
        Edge["Edge Function<br/>/edge geo rewrite"]
        Next["Next.js Runtime v5"]
        Fn["Serverless Functions<br/>Route Handlers + Server Actions"]
        Blobs["Netlify Blobs<br/>store: shapes"]
        CDN["Image CDN<br/>/.netlify/images"]
        Forms["Netlify Forms"]
    end

    subgraph External["External Services"]
        Wiki["Wikipedia REST API"]
        Fonts["Google Fonts CDN"]
    end

    UI --> Next
    UI -->|POST /__forms.html| Forms
    UI -->|GET /quotes/random| Fn
    UI -->|Server Actions| Fn
    Edge -->|rewrite by geo| Next
    Fn --> Blobs
    Fn --> Wiki
    Next --> CDN
    UI --> Fonts
```

### Entry Points

| Type | Path / Route | Auth | Mutable |
|------|--------------|------|---------|
| Page (static) | `/`, `/blobs`, `/classics`, `/image-cdn`, `/edge/*` | None | No |
| Page (dynamic fetch) | `/revalidation` | None | Yes (via Server Action) |
| API Route Handler | `GET /quotes/random` | None | No |
| Server Actions | `uploadShapeAction`, `listShapesAction`, `getShapeAction` | None | Yes (upload) |
| Server Action | `revalidateWiki` (inline in page) | None | Yes (cache invalidation) |
| Edge Function | `GET /edge` → geo rewrite | None | No |
| Netlify Forms | `POST /__forms.html` | None | Yes (form submission) |

### Data Stores

| Store | Technology | Sensitivity | Notes |
|-------|------------|-------------|-------|
| Blob store `shapes` | Netlify Blobs (strong consistency) | Low (demo SVG params) | No size/key limits enforced |
| Static JSON | `data/quotes.json` | Public | Bundled at build time |
| Next.js cache | Tagged ISR (`randomWiki`, 60s TTL) | Low | Publicly invalidatable |
| Form submissions | Netlify Forms backend | PII possible (name, email, message) | No app-level validation |

---

## Risk Register

Severity uses **Impact × Likelihood** for this deployment context (public demo on Netlify).

| ID | Severity | Category | Finding | Location | Recommendation |
|----|----------|----------|---------|----------|----------------|
| R-01 | **High** | Security | Server Actions have no authentication or authorization | `app/blobs/actions.js`, `app/revalidation/page.jsx` | Add auth middleware; protect mutations with session/API key; use `allowedOrigins` for actions |
| R-02 | **High** | Security | Blob upload accepts unsanitized user-controlled keys and JSON payloads | `app/blobs/actions.js:9-15` | Validate/sanitize `parameters.name` (alphanumeric, max length); schema-validate payload; reject unexpected fields |
| R-03 | **High** | Security | Public cache invalidation (`revalidateTag`) callable by anyone | `app/revalidation/page.jsx:41-44` | Move revalidation behind authenticated webhook or signed secret header |
| R-04 | **High** | Security | No rate limiting on API routes or Server Actions | All mutable endpoints | Add Netlify rate limiting, edge middleware, or upstream WAF rules |
| R-05 | **High** | Dependencies | Next.js 15.1.6 has **critical** advisories (24+ GHSA entries) | `package.json` | Upgrade to Next.js ≥ 15.5.19 (or latest patched 15.x) |
| R-06 | **High** | Dependencies | 16 transitive vulnerabilities (10 high) in dev/build toolchain | `package-lock.json` | Upgrade eslint-config-next; run Renovate/npm audit in CI |
| R-07 | **High** | Reliability | Wikipedia fetch has no timeout, retry, or error handling | `app/revalidation/page.jsx:59-67` | Add `fetch` timeout, try/catch, fallback UI; consider circuit breaker |
| R-08 | **High** | Operations | No CI/CD pipeline (no build/lint/audit gate on PR) | — | Add GitHub Actions or GitLab CI: `npm ci`, `npm run build`, `npm run lint`, `npm audit` |
| R-09 | **Medium** | Security | No security headers (CSP, HSTS, X-Frame-Options, etc.) | `next.config.js`, `netlify.toml` | Configure headers in `netlify.toml` or Next.js `headers()` |
| R-10 | **Medium** | Security | Upload disable flag is `NEXT_PUBLIC_*` (client-visible) | `utils.js:37` | Use server-only env var (e.g. `DISABLE_UPLOADS`) for server action guard |
| R-11 | **Medium** | Security | Feedback form email field uses `type="text"` not `type="email"` | `components/feedback-form.jsx:44` | Use `type="email"`; add client/server validation |
| R-12 | **Medium** | Security | No CSRF protection on Server Actions beyond Next.js defaults | All Server Actions | Verify Next.js 15 action CSRF behavior; add origin checks for production |
| R-13 | **Medium** | Data integrity | Blob store has no quotas, TTL, or key namespace per tenant | `app/blobs/actions.js` | Add per-user prefixes, max blob count, and storage limits |
| R-14 | **Medium** | Observability | `console.log` in server action logs full user payloads | `app/blobs/actions.js:15` | Remove or replace with structured logging; redact PII |
| R-15 | **Medium** | Reliability | Missing static asset `/images/corgi.jpg` breaks Image CDN demo | `app/image-cdn/page.jsx`, `public/images/` | Add asset or update references to existing SVG |
| R-16 | **Medium** | Performance | `/quotes/random` forced dynamic — every request hits serverless | `app/quotes/random/route.js:4` | Consider static generation with client-side random selection, or edge caching |
| R-17 | **Medium** | Maintainability | No TypeScript — reduced compile-time safety | Entire codebase | Migrate to TypeScript for production forks |
| R-18 | **Medium** | Maintainability | README documents Next.js 14; project ships 15.1.6 | `README.md:5` | Update documentation to match actual versions |
| R-19 | **Medium** | Operations | No `.env.example` documenting configuration | — | Add `.env.example` with `CONTEXT`, `NEXT_PUBLIC_DISABLE_UPLOADS` |
| R-20 | **Low** | Security | Edge geo routing trusts `context.geo` without explicit fallback | `netlify/edge-functions/rewrite.js:2` | Document behavior; handle missing geo data explicitly |
| R-21 | **Low** | Security | External Google Fonts load (privacy / supply chain) | `styles/globals.css` | Self-host fonts or use `next/font` |
| R-22 | **Low** | Testing | Zero automated tests | — | Add unit tests for utils/generator; e2e for critical flows |
| R-23 | **Low** | Accessibility | Blob list uses `onClick` on `<div>` without keyboard support | `app/blobs/list.jsx:36-44` | Use `<button>` or add `role`, `tabIndex`, keyboard handlers |
| R-24 | **Low** | Code quality | Typo in comment: "mutation has occured" | `app/blobs/editor.jsx:8` | Fix typo (cosmetic) |
| R-25 | **Low** | Platform | `netlify.toml` minimal — no redirects, headers, or plugin config | `netlify.toml` | Expand for production hardening |
| R-26 | **Info** | Security | No secrets committed to repository | `.gitignore` excludes `.env*` | Positive finding — maintain this practice |
| R-27 | **Info** | Architecture | Clear Server/Client component boundaries | `app/blobs/*`, `components/*` | Positive — good pattern to preserve |
| R-28 | **Info** | Dependencies | Renovate configured for dependency updates | `renovate.json` | Positive — ensure Renovate bot is enabled on the repo |
| R-29 | **Info** | Build | Production build succeeds (11 routes) | Verified 2026-06-20 | Positive baseline |

---

## Detailed Findings

### 1. Security

#### 1.1 Unauthenticated Server Actions (R-01, R-02, R-03)

Server Actions are the primary mutation surface. None require a session, API key, or signed webhook.

```9:15:app/blobs/actions.js
// Always be sanitizing data in real sites!
export async function uploadShapeAction({ parameters }) {
    if (uploadDisabled) throw new Error('Sorry, uploads are disabled');

    const key = parameters.name;
    await store().setJSON(key, parameters);
```

The code itself acknowledges missing sanitization. An attacker can:

- **Pollute the blob store** with arbitrary keys and JSON blobs.
- **Enumerate all stored shapes** via `listShapesAction`.
- **Trigger repeated cache rebuilds** via `revalidateWiki`, increasing origin load and Wikipedia API calls.

**Threat model:** On a public Netlify URL, these endpoints are discoverable and callable without a browser session.

#### 1.2 Missing Input Validation (R-02)

`parameters.name` is used directly as the blob key with no length, charset, or collision checks. Malicious keys could include path-like strings or oversized names, potentially causing operational issues depending on Netlify Blobs constraints.

#### 1.3 No Rate Limiting (R-04)

Neither Netlify configuration nor application code implements throttling. Combined with R-01 and R-03, this enables trivial abuse (blob spam, cache stampede).

#### 1.4 Security Headers Absent (R-09)

`next.config.js` only sets `reactStrictMode: true`. No Content-Security-Policy, Strict-Transport-Security, or frame-ancestors protections are configured.

#### 1.5 Secrets Hygiene (R-26 — Positive)

- `.gitignore` correctly excludes `.env*`.
- No API keys, tokens, or credentials found in source.
- Only two env vars referenced: `CONTEXT` (Netlify-injected) and `NEXT_PUBLIC_DISABLE_UPLOADS`.

---

### 2. Dependencies & Supply Chain (R-05, R-06)

`npm audit` (2026-06-20) reports **16 vulnerabilities**:

| Severity | Count | Notable packages |
|----------|-------|------------------|
| Critical | 1 | `next` — 24+ advisories including RCE, SSRF, cache poisoning, DoS |
| High | 10 | `minimatch`, `glob`, `cross-spawn`, `flatted`, `picomatch`, `@typescript-eslint/*` |
| Moderate | 5 | `postcss`, `ajv`, `brace-expansion`, `yaml`, `js-yaml` |

Most high-severity issues are in **dev/build tooling** (ESLint, glob), not runtime production bundles. The **critical Next.js advisories** include RCE in React flight protocol, SSRF via middleware redirects, and Server Action source code exposure — production Netlify deployments should still upgrade promptly.

| Package | Current | Patched target | Notes |
|---------|---------|----------------|-------|
| `next` | 15.1.6 | ≥ 15.5.19 | `npm audit fix --force` resolves to 15.5.19 |
| `eslint-config-next` | 15.1.6 | Match Next.js version | Pin together on upgrade |
| `@netlify/blobs` | 8.1.0 | 8.2.0+ (10.7.9 latest) | Minor; review breaking changes before major bump |

Renovate is configured (`renovate.json`) but extends `local>netlify-templates/renovate-config` — verify this resolves correctly in the HairAudit fork. There is no CI gate to block merges on failing audits.

---

### 3. Reliability & Resilience (R-07, R-15, R-16)

#### Wikipedia Integration

```58:67:app/revalidation/page.jsx
async function RandomWikiArticle() {
    const randomWiki = await fetch(randomWikiUrl, {
        next: { revalidate: revalidateTTL, tags: [tagName] }
    });

    const content = await randomWiki.json();
    let extract = content.extract;
```

No check for `randomWiki.ok`, no timeout, no handling of malformed JSON or missing `extract`. A Wikipedia outage or slow response can cause page errors or long TTFB.

#### Missing Assets

| Reference | Expected | Actual |
|-----------|----------|--------|
| `app/image-cdn/page.jsx` | `/images/corgi.jpg` | **Missing** from `public/images/` |
| `tailwind.config.js` | `/images/noise.png` | Only `noise.svg` exists |

The Image CDN demo page will show broken images in production.

#### Forced Dynamic Route

`app/quotes/random/route.js` sets `dynamic = 'force-dynamic'`, ensuring every quote request invokes a serverless function. For a static JSON dataset, this adds latency and cost without benefit.

---

### 4. Operations & Observability (R-08, R-14, R-19)

| Capability | Status |
|------------|--------|
| CI/CD (build/test/lint on PR) | **Missing** |
| Automated tests | **Missing** |
| Error tracking (Sentry, etc.) | **Missing** |
| Structured logging | **Missing** (console.log only) |
| Health check endpoint | **Missing** |
| `.env.example` | **Missing** |
| Runbooks / incident docs | **Missing** |

Deployment relies entirely on Netlify's built-in build (`netlify.toml`: `npm run build`). Quality gates are limited to optional local `npm run lint`.

---

### 5. Architecture & Maintainability (R-17, R-18, R-27)

**Strengths:**

- Clean App Router structure with focused demo modules per Netlify feature.
- Explicit `'use client'` / `'use server'` boundaries.
- Shared utilities centralized in `utils.js`.
- Static quote data separated in `data/quotes.json`.

**Weaknesses:**

- Pure JavaScript — no compile-time type checking.
- No architectural decision records (ADRs) or API documentation.
- README version drift (Next.js 14 documented, 15.1.6 shipped).
- No `middleware.js` for cross-cutting concerns (auth, headers, geo).
- Two edge paradigms coexist: Netlify Edge Functions and Next.js (no middleware).

---

### 6. Data Flow — Mutable Operations

```mermaid
sequenceDiagram
    participant Attacker
    participant Next as Next.js Server Action
    participant Blobs as Netlify Blobs
    participant Cache as Next.js Cache
    participant Wiki as Wikipedia API

    Note over Attacker,Wiki: Current state — no auth boundary

    Attacker->>Next: uploadShapeAction(arbitrary payload)
    Next->>Blobs: setJSON(key, data)
    Blobs-->>Next: OK

    Attacker->>Next: revalidateWiki()
    Next->>Cache: revalidateTag('randomWiki')
    Note over Cache: Next request triggers refetch
    Next->>Wiki: fetch random article
```

---

## Verification Results (2026-06-20)

| Check | Command | Result |
|-------|---------|--------|
| Dependency install | `npm ci` | ✅ 422 packages |
| Production build | `npm run build` | ✅ 11 routes compiled |
| Lint | `npm run lint` | ✅ No ESLint warnings or errors |
| Vulnerability scan | `npm audit` | ❌ 16 vulnerabilities (1 critical) |
| Unit/integration tests | — | ⚠️ No test script defined |

---

## Production Readiness Checklist

Use this before promoting a fork of this starter beyond demo use:

### Must Have (P0)

- [ ] Upgrade Next.js to latest patched 15.x (≥ 15.5.19)
- [ ] Add authentication for all mutation endpoints
- [ ] Validate and sanitize all Server Action inputs
- [ ] Protect `revalidateTag` behind signed webhook or admin auth
- [ ] Add CI: build + lint + `npm audit --audit-level=high`
- [ ] Add rate limiting at edge or platform level

### Should Have (P1)

- [ ] Security headers (CSP, HSTS, X-Content-Type-Options)
- [ ] Error boundaries and external fetch timeouts/retries
- [ ] Structured logging and error tracking
- [ ] `.env.example` and secrets documentation
- [ ] TypeScript migration
- [ ] Unit and smoke tests

### Nice to Have (P2)

- [ ] ADR documentation
- [ ] Self-hosted fonts via `next/font`
- [ ] Accessibility audit (keyboard nav, ARIA)
- [ ] Performance budget and Lighthouse CI
- [ ] Blob store quotas and TTL policies

---

## Positive Findings

1. **No secrets in repository** — `.env*` gitignored, no hardcoded credentials.
2. **Minimal attack surface** — small codebase, few external integrations.
3. **Clear module boundaries** — each Netlify feature isolated in its own route group.
4. **Renovate configured** — dependency update automation ready.
5. **Build verified** — `npm run build` completes successfully with 11 routes.
6. **Strong blob consistency** — uses `consistency: 'strong'` for read-after-write correctness in demos.

---

## Appendix A: File Inventory

| Category | Key Files |
|----------|-----------|
| Config | `package.json`, `next.config.js`, `netlify.toml`, `tailwind.config.js` |
| Pages | `app/page.jsx`, `app/blobs/page.jsx`, `app/revalidation/page.jsx`, `app/image-cdn/page.jsx`, `app/classics/page.jsx`, `app/edge/*/page.jsx` |
| API | `app/quotes/random/route.js` |
| Server Actions | `app/blobs/actions.js`, `app/revalidation/page.jsx` |
| Edge | `netlify/edge-functions/rewrite.js` |
| Storage | `app/blobs/actions.js`, `data/quotes.json` |
| Components | `components/feedback-form.jsx`, `components/markdown.jsx`, `components/random-quote.jsx` |
| Utils | `utils.js` |

## Appendix B: Environment Variables

| Variable | Scope | Required | Purpose |
|----------|-------|----------|---------|
| `CONTEXT` | Server | Auto (Netlify) | Build/deploy context (`dev`, `production`, etc.) |
| `NEXT_PUBLIC_DISABLE_UPLOADS` | Client + Server | Optional | When `"true"`, disables blob uploads |

## Appendix C: Audit Methodology

1. Static analysis of full repository tree (~42 source/config files).
2. Review of all entry points (pages, route handlers, Server Actions, edge functions).
3. Dependency scan via `npm audit` and `npm outdated`.
4. Production build verification via `npm run build`.
5. Lint verification via `npm run lint`.
6. Configuration review (`next.config.js`, `netlify.toml`, `.gitignore`, `renovate.json`).
7. Threat modeling focused on publicly exposed mutation endpoints and external dependencies.

---

*This report reflects the repository state at audit time. Re-run the audit after significant architectural changes or before production deployment.*
