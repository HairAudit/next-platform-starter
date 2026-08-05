# Architecture Audit & Risk Report

**Repository:** HairAudit/next-platform-starter (`next-netlify-platform-starter`)  
**Audit date:** 2026-08-05  
**Auditor:** Cursor Cloud Agent (daily cron automation)  
**Branch audited:** `main` @ `29734af`  
**Report branch:** `cursor/architecture-audit-risk-report-d8fe`

---

## Executive Summary

This repository is a **Netlify + Next.js 15 App Router demo/starter** showcasing platform primitives (Blobs, Edge Functions, Image CDN, on-demand revalidation, Netlify Forms). It is **not a production SaaS application** — there is no authentication layer, no database, no automated test suite, and no CI/CD pipeline.

| Metric | Value |
|--------|-------|
| **Overall posture** | **Moderate** for demo/starter use; **High** if reused as a production foundation |
| **Critical risks** | 2 |
| **High risks** | 5 |
| **Medium risks** | 7 |
| **Low risks** | 3 |
| **Informational** | 6 |
| **Build status** | ❌ **Fail** (`npm run build`) — Wikipedia prerender regression (see H-04) |
| **Lint status** | ✅ Pass (`npm run lint`) |
| **Dependency vulns** | 17 (1 critical, 14 high, 2 moderate) |

### Regression Alert

**Build failed today** after passing on 2026-08-03. The `/revalidation` page fetches Wikipedia at prerender time without error handling. The API returned HTML (`<!DOCTYPE ...>`) instead of JSON, causing:

```
SyntaxError: Unexpected token '<', "<!DOCTYPE "... is not valid JSON
```

This is the **third observed failure** of this failure mode (also 2026-07-30 and 2026-08-02). H-04 is confirmed as a **recurring operational blocker**, not merely a theoretical risk.

### Top 5 Action Items

| Priority | Risk | Recommendation |
|----------|------|----------------|
| P0 | **H-04** Wikipedia fetch breaks builds | Add try/catch + fallback UI; check `response.ok` before `.json()` |
| P0 | **C-02** `next@15.1.6` critical CVEs | Upgrade to `next@≥15.5.22` |
| P0 | **C-01** Unauthenticated Server Actions | Add auth + rate limiting before any production use |
| P1 | **H-01** No blob input sanitization | Validate/sanitize all blob keys and JSON payloads |
| P1 | **H-02** Zero test coverage / no CI | Add unit/integration tests and GitHub Actions |

---

## Architecture Overview

```mermaid
flowchart TB
    subgraph Client
        Browser[Browser]
    end

    subgraph Netlify["Netlify Platform"]
        CDN[CDN / Image CDN]
        EF[Edge Function<br/>/edge geo rewrite]
        SF[Serverless Functions<br/>Route Handlers + Server Actions]
        Blobs[(Netlify Blobs<br/>store: shapes)]
        Forms[Netlify Forms]
    end

    subgraph External
        Wiki[Wikipedia REST API]
    end

    Browser --> CDN
    Browser --> EF
    Browser --> SF
    SF --> Blobs
    SF --> Wiki
    Browser --> Forms
```

### Technology Stack

| Layer | Technology | Version |
|-------|-----------|---------|
| Framework | Next.js (App Router) | 15.1.6 |
| UI | React | 18.3.1 |
| Styling | Tailwind CSS + daisyUI | 3.4.x / 4.12.x |
| Hosting | Netlify (Next Runtime v5) | — |
| Object store | @netlify/blobs | ^8.1.0 |
| Edge | Netlify Edge Functions | `netlify/edge-functions/rewrite.js` |

### Route Map

| Route | Rendering | Purpose |
|-------|-----------|---------|
| `/` | Static (○) | Landing page, runtime context card, client-fetched quote |
| `/revalidation` | Static (○) | Wikipedia fetch + `revalidateTag` Server Action |
| `/image-cdn` | Static (○) | `next/image` + Netlify Image CDN demo |
| `/edge` | Edge rewrite → `/edge/australia` or `/edge/not-australia` | Geo-based routing |
| `/blobs` | Static (○) | Blob upload/list via Server Actions |
| `/classics` | Static (○) | Netlify Forms feedback demo |
| `/quotes/random` | Dynamic (ƒ) | JSON API returning random movie quote |

### Data Flows

1. **Blob mutations** — Client (`new-shape.jsx`) → `uploadShapeAction` Server Action → Netlify Blobs (`shapes` store, strong consistency).
2. **Cache revalidation** — Form submit → inline `revalidateWiki` Server Action → `revalidateTag('randomWiki')`.
3. **External fetch** — `/revalidation` prerenders with `fetch('https://en.wikipedia.org/api/rest_v1/page/random/summary')` tagged cache (TTL 60s).
4. **Forms** — Client `fetch('/__forms.html')` → Netlify Forms static detection endpoint.

### Codebase Metrics

| Metric | Value |
|--------|-------|
| Source files (`.js`/`.jsx`, excl. deps) | 33 |
| Total lines of application code | ~1,153 |
| Server Actions | 4 (`uploadShapeAction`, `listShapesAction`, `getShapeAction`, `revalidateWiki`) |
| Route handlers | 1 (`/quotes/random`) |
| Edge functions | 1 (`/edge` geo rewrite) |

---

## Risk Register

### Critical

#### C-01 — Unauthenticated Server Actions (Blob Write + Cache Invalidation)

| Field | Detail |
|-------|--------|
| **Location** | `app/blobs/actions.js`, `app/revalidation/page.jsx` |
| **Impact** | Any visitor can upload arbitrary JSON to the blob store and force cache revalidation |
| **Likelihood** | High (public endpoints, no auth gate) |
| **Status** | Open |

`uploadShapeAction` accepts client-supplied `parameters` with no authentication, rate limiting, or schema validation:

```10:16:app/blobs/actions.js
export async function uploadShapeAction({ parameters }) {
    if (uploadDisabled) throw new Error('Sorry, uploads are disabled');

    const key = parameters.name;
    await store().setJSON(key, parameters);
    console.log('Stored shape with parameters:', parameters, 'to key:', key);
}
```

Similarly, `revalidateWiki` is an unauthenticated inline Server Action callable by any form POST:

```41:44:app/revalidation/page.jsx
    async function revalidateWiki() {
        'use server';
        revalidateTag(tagName);
    }
```

**Mitigation:** Add authentication (session/JWT), per-user blob namespaces, rate limiting, and a shared secret or signed webhook for `revalidateTag` triggers. The `uploadDisabled` env flag is a demo safeguard only — it is client-bypassable and not a security control.

---

#### C-02 — Next.js 15.1.6 Has Critical & High CVEs

| Field | Detail |
|-------|--------|
| **Location** | `package.json` → `next@15.1.6` |
| **Impact** | Multiple known vulnerabilities including critical RCE-class issues, SSRF in Server Actions, DoS in App Router Server Actions, middleware bypass |
| **Likelihood** | Medium–High depending on deployment surface |
| **Status** | Open (unchanged since 2026-07-02) |

`npm audit` reports **17 vulnerabilities**, with `next` as the primary affected package. Fix available: upgrade to `next@15.5.22`.

Notable advisories affecting this codebase's patterns:
- **GHSA-9qr9-h5gf-34mp** — RCE in React flight protocol (CVSS 10.0)
- **GHSA-m99w-x7hq-7vfj** — DoS via Server Actions (relevant: `/blobs`, `/revalidation`)
- **GHSA-89xv-2m56-2m9x** — SSRF in Server Actions on custom servers
- **GHSA-p9j2-gv94-2wf4** — SSRF via rewrite destination hostname
- **GHSA-955p-x3mx-jcvp** — Unauthenticated disclosure of internal Server Function endpoints

**Mitigation:** Upgrade `next` and `eslint-config-next` to `≥15.5.22`. Run full regression (`npm run build`, manual smoke test of all demo routes).

---

### High

#### H-01 — No Blob Input Sanitization or Schema Validation

| Field | Detail |
|-------|--------|
| **Location** | `app/blobs/actions.js` |
| **Impact** | Arbitrary JSON keys/names stored; potential key collision, store pollution, oversized payloads |
| **Likelihood** | High when uploads enabled |
| **Status** | Open (acknowledged in code comment) |

The code itself notes: `// Always be sanitizing data in real sites!` — but no sanitization is implemented. Blob keys come directly from `parameters.name` with no length limits, character whitelist, or JSON schema enforcement.

**Mitigation:** Zod/JSON Schema validation, max payload size, key allowlist (`^[a-z0-9-]+$`), server-side name generation instead of client trust.

---

#### H-02 — Zero Automated Tests and No CI/CD Pipeline

| Field | Detail |
|-------|--------|
| **Location** | Entire repository |
| **Impact** | Regressions undetected; dependency upgrades risky; no build gate on PRs |
| **Likelihood** | Certain over time |
| **Status** | Open |

No `*.test.*` / `*.spec.*` files. No `.github/workflows/`. No `test` script in `package.json`. Today's build failure would not have been caught before merge without CI.

**Mitigation:** Add Jest/Vitest + Playwright smoke tests for each demo route. Add GitHub Actions workflow: `lint → build → test → npm audit`.

---

#### H-03 — Unauthenticated Cache Tag Invalidation

| Field | Detail |
|-------|--------|
| **Location** | `app/revalidation/page.jsx` |
| **Impact** | Attackers can trigger repeated background rebuilds (resource exhaustion / cost) |
| **Likelihood** | Medium |
| **Status** | Open |

Any visitor can POST to the `revalidateWiki` Server Action form, calling `revalidateTag('randomWiki')` without authentication.

**Mitigation:** Protect with signed webhook secret, API key header check, or authenticated admin route.

---

#### H-04 — External Wikipedia Fetch at Build Time (Active Build Blocker)

| Field | Detail |
|-------|--------|
| **Location** | `app/revalidation/page.jsx` → `RandomWikiArticle` |
| **Impact** | Build/deploy failure when Wikipedia returns non-JSON (rate limit, outage, HTML error page, redirect body) |
| **Likelihood** | **High** — failed 2026-07-30, 2026-08-02, passed 2026-08-03, **failed again 2026-08-05** |
| **Status** | Open — **active recurring regression** |

```58:63:app/revalidation/page.jsx
async function RandomWikiArticle() {
    const randomWiki = await fetch(randomWikiUrl, {
        next: { revalidate: revalidateTTL, tags: [tagName] }
    });

    const content = await randomWiki.json();
```

No `response.ok` check, no try/catch, no fallback content. Wikipedia's random endpoint returns HTTP 303 redirects; during prerender the fetch can receive HTML error pages instead of JSON.

**Build error (2026-08-05):**
```
Error occurred prerendering page "/revalidation"
SyntaxError: Unexpected token '<', "<!DOCTYPE "... is not valid JSON
Export encountered an error on /revalidation/page: /revalidation, exiting the build.
```

**Mitigation:** Wrap fetch in try/catch; validate `Content-Type`; provide static fallback article; consider `dynamic = 'force-dynamic'` or moving fetch to client-side for demo purposes.

---

#### H-05 — No Security Headers Configured

| Field | Detail |
|-------|--------|
| **Location** | Missing `middleware.js`, `next.config.js` headers |
| **Impact** | No CSP, HSTS, X-Frame-Options, Referrer-Policy at application level |
| **Likelihood** | Medium for production reuse |
| **Status** | Open |

`next.config.js` contains only `reactStrictMode: true`. No `middleware.ts` exists. Netlify may provide some headers at platform level, but the app defines none.

**Mitigation:** Add `headers()` in `next.config.js` or Netlify `_headers` file; implement CSP appropriate for the app's inline styles and external links.

---

### Medium

#### M-01 — Transitive Dependency Vulnerabilities (postcss, sharp, glob, etc.)

14 high-severity issues in dev/build transitive deps (postcss, sharp, brace-expansion, picomatch, flatted, cross-spawn). Most resolve via `next` upgrade. PostCSS file-read CVEs are build-time risk.

**Mitigation:** Upgrade `next`; run `npm audit fix`; pin postcss `≥8.5.18`.

---

#### M-02 — Client-Controlled Blob Key Names

Blob object keys are user-supplied via `parameters.name`. Malicious keys could include path-like strings or overwrite existing entries.

**Mitigation:** Server-generated UUIDs; treat `name` as display-only metadata.

---

#### M-03 — No Rate Limiting on Any Endpoint

Server Actions, `/quotes/random`, and form submissions have no rate limiting. Susceptible to abuse/cost amplification on Netlify.

**Mitigation:** Netlify rate limiting, edge middleware, or upstream WAF.

---

#### M-04 — Feedback Form Lacks Client-Side Input Validation Beyond HTML5

| Field | Detail |
|-------|--------|
| **Location** | `components/feedback-form.jsx` |
| **Impact** | Email field uses `type="text"` not `type="email"`; no maxlength; spam potential |
| **Status** | Open |

**Mitigation:** Proper input types, maxlength, honeypot field, Netlify spam filtering.

---

#### M-05 — `console.log` of Sensitive-ish Data in Server Actions

`uploadShapeAction` logs full parameters server-side. In production logging pipelines this could leak user data.

**Mitigation:** Remove or gate behind debug flag.

---

#### M-06 — README Version Drift

README references "Next.js 14" but `package.json` pins Next.js 15.1.6. Documentation inconsistency increases onboarding risk.

**Mitigation:** Update README to reflect Next.js 15.

---

#### M-07 — Renovate Config Depends on External Template

`renovate.json` extends `local>netlify-templates/renovate-config` — if that template is unavailable or misconfigured, automated dependency updates may not run.

**Mitigation:** Verify Renovate bot is enabled on the repo; consider inline config for critical deps like `next`.

---

### Low

#### L-01 — Outdated Browserslist / caniuse-lite

Build emits: `Browserslist: caniuse-lite is outdated`. Minor build hygiene issue.

**Mitigation:** `npx update-browserslist-db@latest`

---

#### L-02 — ESLint 8.x (Deprecated)

`eslint@8.57.1` is past EOL. `eslint-config-next@15.1.6` pins this version.

**Mitigation:** Upgrade with Next.js 15.5.x toolchain.

---

#### L-03 — No `.env.example`

`.gitignore` references `!.env.example` but no example file exists. Developers may not know about `NEXT_PUBLIC_DISABLE_UPLOADS` or `CONTEXT`.

**Mitigation:** Add `.env.example` documenting available env vars.

---

### Informational

| ID | Finding |
|----|---------|
| I-01 | No secrets or API keys in source (good) |
| I-02 | No `dangerouslySetInnerHTML`, `eval`, or `innerHTML` usage (good) |
| I-03 | `.gitignore` correctly excludes `.env*` files |
| I-04 | Edge function geo-routing is read-only rewrite — minimal attack surface |
| I-05 | `corgi.jpg` asset present in `public/images/` (verified 2026-08-05) |
| I-06 | `main` branch unchanged at `29734af` since 2026-07-02 — no upstream fixes merged |

---

## Dependency & Supply Chain Analysis

### Direct Dependencies

| Package | Version | Role | Risk |
|---------|---------|------|------|
| next | 15.1.6 | Framework | **Critical** — multiple CVEs |
| react / react-dom | 18.3.1 | UI | Low |
| @netlify/blobs | ^8.1.0 | Object store | Low (platform-managed auth) |
| markdown-to-jsx | ^7.4.5 | Markdown rendering | Low (static content only) |
| bright | ^0.8.5 | Syntax highlighting | Low |
| blobshape | ^1.0.0 | SVG generation | Low |
| unique-names-generator | ^4.7.1 | Name generation | Low |

### npm audit Summary (2026-08-05)

```
17 vulnerabilities (2 moderate, 14 high, 1 critical)
```

| Package | Severity | Fix |
|---------|----------|-----|
| next | Critical + High | Upgrade to 15.5.22 |
| postcss | High | Upgrade (via next) |
| sharp | High | Upgrade (via next) |
| brace-expansion, glob, picomatch, flatted, cross-spawn, js-yaml, minimatch | High | Transitive; `npm audit fix` |
| ajv, yaml | Moderate | `npm audit fix` |

---

## Build & Runtime Verification

| Check | Result | Notes |
|-------|--------|-------|
| `npm install` | ✅ | 422 packages |
| `npm run build` | ❌ | **Failed** — `/revalidation` prerender error (Wikipedia HTML response) |
| `npm run lint` | ✅ | No ESLint warnings or errors |
| `npm audit` | ⚠️ | 17 vulnerabilities (unchanged) |
| Tests | ❌ | None exist |
| CI/CD | ❌ | No GitHub Actions or GitLab CI |

### Build Error (2026-08-05)

```
▲ Next.js 15.1.6
   Creating an optimized production build ...
 ✓ Compiled successfully
   Generating static pages (8/11)
Error occurred prerendering page "/revalidation"
SyntaxError: Unexpected token '<', "<!DOCTYPE "... is not valid JSON
Export encountered an error on /revalidation/page: /revalidation, exiting the build.
```

---

## Security Architecture Gaps

| Control | Present | Notes |
|---------|---------|-------|
| Authentication | ❌ | No auth of any kind |
| Authorization | ❌ | No RBAC or resource ownership |
| Input validation | ❌ | Server Actions accept raw client data |
| Rate limiting | ❌ | No throttling |
| CSRF protection | ⚠️ | Next.js Server Actions have built-in origin check; Netlify Forms has platform handling |
| CSP / Security headers | ❌ | Not configured |
| Secrets management | N/A | No secrets used |
| Encryption at rest | ✅ | Netlify Blobs (platform-managed) |
| Audit logging | ❌ | Only `console.log` in blob action |
| Error handling | ❌ | Wikipedia fetch has no error boundary — **active build blocker** |
| Dependency scanning | ❌ | No automated audit in CI |

---

## Recommendations (Prioritized Roadmap)

### Immediate (P0)

1. **Harden Wikipedia prerender** — add error handling and fallback content in `app/revalidation/page.jsx` to prevent build failures.
2. **Upgrade Next.js** to `≥15.5.22` to resolve critical CVEs.
3. **Document** that Server Actions are intentionally unauthenticated for demo purposes; add `NEXT_PUBLIC_DISABLE_UPLOADS=true` to production deploy if blobs are not needed.

### Short-term (P1)

4. Add **Zod schema validation** to all Server Action inputs.
5. Add **GitHub Actions CI** with `lint`, `build`, `npm audit --audit-level=high`.
6. Protect `revalidateTag` behind **signed webhook** or auth.

### Medium-term (P2)

7. Add **Playwright smoke tests** for all routes.
8. Configure **security headers** via `next.config.js` or `public/_headers`.
9. Add **rate limiting** via Netlify Edge or middleware.
10. Create `.env.example` and update README to Next.js 15.

---

## Trend Analysis

| Date | Build | Vulns | Critical | High | Notes |
|------|-------|-------|----------|------|-------|
| 2026-07-28 | ✅ | 17 | 1 | 14 | 21st consecutive pass |
| 2026-07-29 | ✅ | 17 | 1 | 14 | 22nd consecutive pass |
| 2026-07-30 | ❌ | 17 | 1 | 14 | Wikipedia fetch failed at prerender — 22-day streak broken |
| 2026-08-01 | ✅ | 17 | 1 | 14 | Build recovered; security posture unchanged |
| 2026-08-02 | ❌ | 17 | 1 | 14 | Regression — same Wikipedia prerender failure |
| 2026-08-03 | ✅ | 17 | 1 | 14 | Build recovered; underlying fragility remains |
| **2026-08-05** | **❌** | **17** | **1** | **14** | **Third Wikipedia prerender failure; security posture unchanged** |

**Risk posture: MODERATE (elevated operational risk)** — H-04 is now a confirmed **recurring** build blocker (3 failures in 7 days). Security posture unchanged (still unpatched `next@15.1.6`, unauthenticated Server Actions, no CI).

---

## Appendix

### Files Reviewed

- `app/` — all pages, route handlers, server actions (18 files)
- `components/` — all UI components (11 files)
- `netlify/edge-functions/rewrite.js`
- `netlify.toml`, `next.config.js`, `package.json`, `utils.js`
- `renovate.json`, `.eslintrc.json`, `.gitignore`
- `public/__forms.html`, `data/quotes.json`

### Audit Methodology

1. Static code review of all application source files
2. Dependency analysis via `npm audit`
3. Production build verification via `npm run build`
4. Lint verification via `npm run lint`
5. Architecture mapping of data flows and trust boundaries
6. Comparison with prior audit reports (2026-08-02, 2026-08-03)

---

*This report is generated automatically by the daily architecture audit cron job. It is informational and does not constitute a penetration test or formal security certification.*
