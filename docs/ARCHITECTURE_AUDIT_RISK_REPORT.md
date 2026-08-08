# Architecture Audit & Risk Report

**Repository:** `next-netlify-platform-starter` (HairAudit/next-platform-starter)  
**Audit date:** 2026-08-08  
**Branch audited:** `main` (report generated on `cursor/architecture-audit-risk-report-bb35`)  
**Auditor:** Cursor Cloud Agent (scheduled automation)

---

## Executive Summary

This repository is a **Netlify platform starter / demo application** built with Next.js 15 App Router. It showcases Netlify primitives (Blobs, Forms, Image CDN, Edge Functions, on-demand revalidation) rather than serving as a production SaaS.

| Dimension | Rating | Summary |
|-----------|--------|---------|
| Architecture clarity | **Good** | Clean App Router layout; patterns are easy to follow |
| Production readiness | **Low** | Demo by design; no auth, tests, or CI |
| Security posture | **Moderate (demo) / High (if reused)** | Unauthenticated Server Actions, no input validation |
| Dependency health | **Poor** | 18 npm audit findings including 1 critical Next.js CVE |
| Operational reliability | **Moderate** | External Wikipedia fetch; missing static assets |

**Top 5 risks requiring immediate attention if this codebase evolves beyond a demo:**

1. **Critical:** Next.js 15.1.6 has a CVSS 10.0 RCE advisory (GHSA-9qr9-h5gf-34mp) — upgrade to ≥15.1.9 (audit recommends 15.5.23).
2. **High:** Unauthenticated Server Actions allow arbitrary blob writes and cache invalidation.
3. **High:** No CI/CD pipeline, automated testing, or dependency scanning.
4. **Medium:** Stored blob data flows into SVG `d` attributes without sanitization.
5. **Medium:** Missing static assets (`corgi.jpg`, `noise.png`) degrade demo reliability.

---

## Architecture Overview

### System Context

```
┌─────────────────────────────────────────────────────────────────┐
│                        Netlify Platform                          │
│  ┌─────────────┐  ┌──────────────┐  ┌─────────────────────────┐ │
│  │ Edge Fn     │  │ Image CDN    │  │ Blobs / Forms / Cache   │ │
│  │ (geo route) │  │ (/.netlify/) │  │ (serverless primitives) │ │
│  └──────┬──────┘  └──────┬───────┘  └───────────┬─────────────┘ │
│         │                │                      │                │
│  ┌──────┴────────────────┴──────────────────────┴──────────────┐ │
│  │              Next.js 15 App Router (RSC + Client Islands)     │ │
│  │  Pages: /, /blobs, /classics, /edge/*, /image-cdn, /revalidation │
│  │  API:   GET /quotes/random (force-dynamic)                    │ │
│  └───────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
         ▲                              ▲
         │                              │
    Wikipedia API                  Browser clients
```

### Layer Breakdown

| Layer | Location | Responsibility |
|-------|----------|----------------|
| Routing & pages | `app/` | App Router pages, Route Handler, inline Server Actions |
| UI components | `components/` | Layout, forms, markdown rendering, cards |
| Server logic | `app/blobs/actions.js`, `app/revalidation/page.jsx` | Blob CRUD, cache revalidation |
| Client islands | `'use client'` modules | Interactive UI, form submission, blob editor |
| Edge | `netlify/edge-functions/rewrite.js` | Geo-based URL rewrite for `/edge` |
| Static assets | `public/` | Icons, form detection stub, images |
| Data | `data/quotes.json` | Static JSON bundled into Route Handler |
| Utilities | `utils.js` | Netlify context, naming helpers, upload flag |

### Rendering Model (verified via `npm run build`)

| Route | Build output | Pattern |
|-------|--------------|---------|
| `/` | ○ Static | RSC; client `RandomQuote` fetches `/quotes/random` |
| `/revalidation` | ○ Static | Async RSC + Wikipedia fetch (`revalidate: 60`, tagged cache) |
| `/image-cdn` | ○ Static | RSC + client image size overlay |
| `/edge`, `/edge/australia`, `/edge/not-australia` | ○ Static | RSC; `/edge` rewritten at edge by geo |
| `/blobs` | ○ Static | RSC shell + client editor via Server Actions |
| `/classics` | ○ Static | RSC + client Netlify Forms submission |
| `/quotes/random` | ƒ Dynamic | Route Handler with `force-dynamic` |

No `middleware.js`, no `export const runtime = 'edge'` in app code, no page-level ISR exports.

### Deployment Configuration

```toml
# netlify.toml
[build]
  publish = ".next"
  command = "npm run build"
```

- Minimal Netlify config: build command and publish directory only.
- No security headers, redirects, or environment variable declarations in-repo.
- Edge functions auto-discovered from `netlify/edge-functions/`.
- Requires Netlify Next Runtime v5 per README.

### Data Flow Patterns

1. **Static JSON → API** — `app/quotes/random/route.js` imports `data/quotes.json`, returns random entry. Client fetches with `cache: 'no-store'`.
2. **Tagged fetch cache** — `app/revalidation/page.jsx` fetches Wikipedia with `next: { revalidate: 60, tags: ['randomWiki'] }`. Form triggers `revalidateTag` via Server Action.
3. **Server Actions → Netlify Blobs** — `uploadShapeAction`, `listShapesAction`, `getShapeAction` use `getStore({ name: 'shapes', consistency: 'strong' })`.
4. **Netlify Forms (SPA pattern)** — Hidden static form in `public/__forms.html` for detection; live form POSTs to `/__forms.html`.
5. **Edge rewrite** — `/edge` requests routed by `context.geo?.country?.code === 'AU'`.

### External Integrations

| Integration | Files | Notes |
|-------------|-------|-------|
| Netlify Blobs | `app/blobs/actions.js` | Strong-consistency store `shapes` |
| Netlify Forms | `public/__forms.html`, `components/feedback-form.jsx` | Requires Forms enabled in Netlify UI |
| Netlify Image CDN | `app/image-cdn/page.jsx` | `/.netlify/images?url=...&w=...` |
| Netlify Edge Functions | `netlify/edge-functions/rewrite.js` | Geo IP routing |
| Wikipedia REST API | `app/revalidation/page.jsx` | Build-time + runtime fetch dependency |
| Renovate | `renovate.json` | Extends `local>netlify-templates/renovate-config` |

No databases, OAuth, payment, email APIs, or CMS integrations.

---

## Risk Register

Severity scale: **Critical** > **High** > **Medium** > **Low** > **Info**

| ID | Severity | Category | Risk | Location | Impact | Likelihood |
|----|----------|----------|------|----------|--------|------------|
| R-01 | **Critical** | Dependency | Next.js 15.1.6 vulnerable to RCE in React flight protocol (GHSA-9qr9-h5gf-34mp, CVSS 10.0) | `package.json` | Remote code execution on affected deployments | High |
| R-02 | **High** | Security | Unauthenticated blob write via Server Action | `app/blobs/actions.js` | Arbitrary data storage, quota exhaustion, content injection | High if public |
| R-03 | **High** | Security | Unauthenticated cache invalidation via Server Action | `app/revalidation/page.jsx` | DoS via forced rebuilds, increased origin load | Medium |
| R-04 | **High** | Dependency | 15 additional high-severity npm audit findings (Next.js DoS, Server Components, transitive) | `package-lock.json` | Service disruption, information exposure | Medium–High |
| R-05 | **High** | Operations | No CI/CD, automated tests, or dependency scanning | Repository-wide | Regressions and vulnerabilities ship undetected | High |
| R-06 | **Medium** | Security | Stored blob parameters rendered in SVG `d` attribute without sanitization | `app/blobs/renderer.jsx` | SVG/path injection if malicious data stored | Medium |
| R-07 | **Medium** | Security | No security headers (CSP, HSTS, X-Frame-Options) | `next.config.js`, `netlify.toml` | Increased XSS/clickjacking surface | Medium |
| R-08 | **Medium** | Security | No rate limiting on Server Actions or Route Handler | `app/blobs/actions.js`, `app/quotes/random/route.js` | Abuse, quota exhaustion | Medium |
| R-09 | **Medium** | Reliability | Wikipedia API dependency at build and runtime | `app/revalidation/page.jsx` | Flaky builds when Wikipedia unreachable | Medium |
| R-10 | **Medium** | Reliability | Missing static assets (`corgi.jpg`, `noise.png`) | `app/image-cdn/page.jsx`, `tailwind.config.js` | Broken demo pages, 404s | High |
| R-11 | **Medium** | Maintainability | No TypeScript; entire codebase is JS/JSX | Repository-wide | No compile-time type safety | Ongoing |
| R-12 | **Low** | Security | `NEXT_PUBLIC_DISABLE_UPLOADS` exposed in client bundle | `utils.js` | Upload-disable flag visible to clients (bypassable) | Low |
| R-13 | **Low** | Security | Feedback form email field uses `type="text"` not `type="email"` | `components/feedback-form.jsx` | Weak client-side validation | Low |
| R-14 | **Low** | Security | Edge geo routing trusts `context.geo` without additional validation | `netlify/edge-functions/rewrite.js` | Expected for demo; not a security boundary | Low |
| R-15 | **Info** | Documentation | README references Next 14; code is Next 15 | `README.md` | Developer confusion | Low |
| R-16 | **Info** | Code quality | Console logging in production paths | `app/blobs/actions.js:15`, `app/blobs/list.jsx` | Log noise, potential data leakage | Low |
| R-17 | **Info** | Code quality | Dead code: `components/cards-grid.jsx`, empty `cards` array | `app/page.jsx` | Maintenance clutter | Low |

---

## Detailed Findings

### R-01: Critical Next.js Vulnerability

**Current version:** `next@15.1.6` (pinned)

**npm audit summary:** 18 vulnerabilities (1 critical, 15 high, 2 moderate)

Key Next.js advisories affecting this version:

| Advisory | Severity | CVSS | Fixed in |
|----------|----------|------|----------|
| [GHSA-9qr9-h5gf-34mp](https://github.com/advisories/GHSA-9qr9-h5gf-34mp) — RCE in React flight protocol | Critical | 10.0 | ≥15.1.9 |
| [GHSA-67rr-84xm-4c7r](https://github.com/advisories/GHSA-67rr-84xm-4c7r) — DoS via cache poisoning | High | 7.5 | ≥15.1.8 |
| [GHSA-mwv6-3258-q52c](https://github.com/advisories/GHSA-mwv6-3258-q52c) — DoS with Server Components | High | 7.5 | ≥15.1.10 |
| [GHSA-w37m-7fhw-fmv9](https://github.com/advisories/GHSA-w37m-7fhw-fmv9) — Server Actions source code exposure | Moderate | 5.3 | ≥15.1.10 |
| [GHSA-4342-x723-ch2f](https://github.com/advisories/GHSA-4342-x723-ch2f) — Middleware redirect SSRF | Moderate | 6.5 | ≥15.4.7 |

**Recommendation:** Upgrade `next` and `eslint-config-next` to ≥15.5.22 (npm audit suggests 15.5.23). Re-run `npm audit` and `npm run build` after upgrade.

### R-02 / R-03: Unauthenticated Server Actions

Blob operations accept user-controlled input with no authentication:

```9:16:app/blobs/actions.js
// Always be sanitizing data in real sites!
export async function uploadShapeAction({ parameters }) {
    if (uploadDisabled) throw new Error('Sorry, uploads are disabled');

    const key = parameters.name;
    await store().setJSON(key, parameters);
    console.log('Stored shape with parameters:', parameters, 'to key:', key);
}
```

- `uploadShapeAction`: writes arbitrary JSON to any key derived from user input.
- `listShapesAction` / `getShapeAction`: enumerate and read all stored blobs.
- Upload disable is gated by `NEXT_PUBLIC_DISABLE_UPLOADS` — a client-visible env var that can be bypassed by direct Server Action invocation.

Cache revalidation is similarly unprotected:

```41:44:app/revalidation/page.jsx
    async function revalidateWiki() {
        'use server';
        revalidateTag(tagName);
    }
```

No CSRF token, no auth gate, no rate limiting. Acceptable for a demo; **unsafe for production reuse**.

### R-06: SVG Injection Surface

```24:24:app/blobs/renderer.jsx
                    <path id="blob" d={svgPath} fill={`url(#${uniqueGradientId})`} />
```

Blob parameters (including `svgPath`) are stored via Server Actions and rendered directly. A malicious actor could store crafted SVG path data. React mitigates some XSS vectors, but stored content injection remains a concern.

### R-07: Missing Security Headers

`next.config.js` contains only `reactStrictMode: true`. No `headers()` configuration. `netlify.toml` has no `[[headers]]` blocks. Recommended additions for production:

- `Content-Security-Policy`
- `Strict-Transport-Security`
- `X-Frame-Options` / `frame-ancestors`
- `X-Content-Type-Options`
- `Referrer-Policy`

### R-09 / R-10: Reliability Issues

**Wikipedia dependency:** `app/revalidation/page.jsx` fetches `https://en.wikipedia.org/api/rest_v1/page/random/summary` during static generation and at runtime. Build failures occur when Wikipedia is unreachable.

**Missing assets:**

| Referenced | Present in `public/images/` |
|------------|----------------------------|
| `corgi.jpg` | ❌ Missing |
| `noise.png` | ❌ Missing (only `noise.svg` exists) |
| `grid-bg.svg` | ✅ Present |
| `github-mark-white.svg` | ✅ Present |

### Environment Variables

| Variable | Exposure | Purpose |
|----------|----------|---------|
| `CONTEXT` | Server-only | Netlify build/deploy context |
| `NEXT_PUBLIC_DISABLE_UPLOADS` | Client bundle | Disables blob uploads when `"true"` |

No `.env.example` file. No secrets in codebase (appropriate for this demo).

---

## Testing & CI Gaps

| Capability | Status |
|------------|--------|
| Unit / integration / e2e tests | ❌ None |
| GitHub Actions / GitLab CI | ❌ None |
| Pre-commit hooks | ❌ None |
| `npm run build` | ✅ Passes |
| `npm run lint` | ✅ Passes |
| Type checking | N/A (no TypeScript) |
| Dependency scanning in CI | ❌ Manual only |
| Security headers validation | ❌ None |

---

## Recommendations

### P0 — Immediate (before any production use)

| # | Action | Addresses |
|---|--------|-----------|
| 1 | Upgrade `next` to ≥15.5.22 and re-run audit | R-01, R-04 |
| 2 | Add authentication and input validation to all Server Actions | R-02, R-03, R-06 |
| 3 | Protect `revalidateTag` behind authenticated webhook or admin gate | R-03 |
| 4 | Add CI pipeline: `lint` + `build` + `npm audit --audit-level=high` on every PR | R-05 |

### P1 — Short-term

| # | Action | Addresses |
|---|--------|-----------|
| 5 | Restore missing assets or update references (`corgi.jpg`, `noise.png`) | R-10 |
| 6 | Configure security headers in `netlify.toml` or `next.config.js` | R-07 |
| 7 | Add rate limiting for Server Actions and public API routes | R-08 |
| 8 | Move upload-disable flag to server-only env var | R-12 |
| 9 | Add basic tests for Route Handler and Server Actions | R-05 |
| 10 | Update README to reflect Next 15; document env vars | R-15 |

### P2 — Medium-term

| # | Action | Addresses |
|---|--------|-----------|
| 11 | Migrate to TypeScript for compile-time safety | R-11 |
| 12 | Add `.env.example` with documented variables | — |
| 13 | Remove console.log from production code paths | R-16 |
| 14 | Add `SECURITY.md` with vulnerability reporting process | — |
| 15 | Consider mocking Wikipedia in build for reliability | R-09 |

---

## Appendix: File Inventory

### Server Actions & API Routes

| File | Exports | Auth | Validation |
|------|---------|------|------------|
| `app/blobs/actions.js` | `uploadShapeAction`, `listShapesAction`, `getShapeAction` | None | None |
| `app/revalidation/page.jsx` | `revalidateWiki` (inline) | None | None |
| `app/quotes/random/route.js` | `GET` handler | N/A (read-only) | N/A |

### Client Components

| Component | Data source |
|-----------|-------------|
| `random-quote.jsx` | `fetch('/quotes/random')` |
| `feedback-form.jsx` | `fetch('/__forms.html')` POST |
| Blob editor stack | Server Actions via `@netlify/blobs` |
| `image-with-size-overlay.jsx` | Performance API |

### Edge Functions

| File | Trigger | Behavior |
|------|---------|----------|
| `netlify/edge-functions/rewrite.js` | `path: '/edge'` | Geo-based rewrite to `/edge/australia` or `/edge/not-australia` |

---

## Audit Methodology

This report was generated by:

1. Full repository file inventory and dependency analysis
2. Static code review of all `app/`, `components/`, `netlify/`, and configuration files
3. `npm audit` vulnerability scan (18 findings)
4. `npm run build` verification (successful, 11 static + 1 dynamic route)
5. Environment variable and secrets surface scan
6. Cross-reference with prior automation memory (2026-08-06 audit on related branch)

**Limitations:** This is a static analysis audit. No penetration testing, runtime security scanning, or Netlify platform configuration review was performed. Production Netlify site settings (Forms enablement, Blobs quotas, access controls) were not inspected.

---

*Report generated by Cursor Cloud Agent scheduled automation. Next scheduled audit: daily at 04:00 UTC.*
