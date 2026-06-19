# Architecture Audit & Risk Report

**Repository:** `next-netlify-platform-starter`  
**Audit date:** 2026-06-19  
**Branch:** `cursor/architecture-audit-risk-report-bfdd`  
**Auditor:** Automated architecture audit (Cursor Cloud Agent)

---

## Executive Summary

This repository is a **Netlify + Next.js platform starter** — a small demonstration application showcasing Netlify Core Primitives (Edge Functions, Blobs, Image CDN, Forms, cache revalidation) alongside Next.js 15 App Router patterns. It is **not a production SaaS application**.

| Dimension | Assessment |
|-----------|------------|
| **Overall risk (as demo)** | Low |
| **Overall risk (if forked for production as-is)** | High |
| **Build health** | Passing (`npm run build`, `npm run lint`) |
| **Dependency vulnerabilities** | 16 (1 critical, 10 high, 5 moderate) — includes **Next.js 15.1.6** |
| **Test coverage** | 0% |
| **Auth / data layer** | Not implemented |

### Top 5 Risks

| # | Risk | Severity | Priority |
|---|------|----------|----------|
| 1 | Unauthenticated Server Actions (blob writes, cache revalidation) | Medium | P1 |
| 2 | No input validation or sanitization on user-submitted blob data | Medium | P1 |
| 3 | Zero automated test coverage | Medium | P2 |
| 4 | 16 npm audit vulnerabilities (1 critical in `next@15.1.6`) | High | P1 |
| 5 | No CI/CD pipeline or deployment gates | Low–Medium | P3 |

---

## 1. System Overview

### Purpose

A demo site for Netlify platform features with live deployment at [nextjs-platform-starter.netlify.app](https://nextjs-platform-starter.netlify.app/).

### Tech Stack

| Layer | Technology | Version |
|-------|------------|---------|
| Framework | Next.js (App Router) | 15.1.6 |
| UI | React | 18.3.1 |
| Styling | Tailwind CSS + DaisyUI | 3.4 / 4.12 |
| Language | JavaScript (no TypeScript) | — |
| Platform | Netlify | — |
| Storage | Netlify Blobs (`@netlify/blobs`) | ^8.1.0 |
| Build output | `.next` | — |

### Repository Shape

- **Single app** — one `package.json`, ~78 tracked files, ~30 source files
- **No monorepo**, no workspaces
- **No database**, migrations, or ORM

### Documentation Drift

README references **Next.js 14**; `package.json` pins **Next.js 15.1.6**. This creates onboarding confusion and may mislead dependency upgrade planning.

---

## 2. Architecture

### High-Level Diagram

```mermaid
flowchart TB
    subgraph Client["Browser"]
        Pages["App Router Pages<br/>(RSC + Client Components)"]
        RF["RandomQuote fetch"]
        FF["FeedbackForm POST"]
    end

    subgraph Netlify["Netlify Platform"]
        Edge["Edge Function<br/>/edge geo rewrite"]
        Fn["Serverless Functions<br/>(Route Handlers + Server Actions)"]
        Blobs["Netlify Blob Store<br/>shapes"]
        Forms["Netlify Forms"]
        CDN["Image CDN"]
    end

    subgraph External["External Services"]
        Wiki["Wikipedia API"]
        GFonts["Google Fonts CDN"]
    end

    Pages --> Fn
    RF --> Fn
    FF --> Forms
    Edge --> Pages
    Fn --> Blobs
    Fn --> Wiki
    Pages --> CDN
    Pages --> GFonts
```

### Routing & Rendering

| Route | Pattern | Notes |
|-------|---------|-------|
| `/` | Server Component + client fetch | Quote loaded post-mount |
| `/blobs` | Server page + client editor | Server Actions for CRUD |
| `/revalidation` | Async Server Component | Inline Server Action for `revalidateTag` |
| `/image-cdn` | Server Component | `next/image` demo |
| `/classics` | Server page + client form | Netlify Forms |
| `/edge/*` | Static pages | Routed via Netlify Edge Function |
| `/quotes/random` | Route Handler (`GET`) | Force-dynamic, no auth |

### Key Architectural Patterns

- **App Router** with root layout shell (`app/layout.jsx`)
- **Server Actions** for blob CRUD (`app/blobs/actions.js`) and cache invalidation (`app/revalidation/page.jsx`)
- **No Next.js middleware** — geo-routing handled by Netlify Edge Function (`netlify/edge-functions/rewrite.js`)
- **No API authentication layer**
- **Static JSON** as primary read data source (`data/quotes.json`)

### Data Layer

| Source | Type | Persistence |
|--------|------|-------------|
| Quotes | Static JSON file | Build-time |
| User shapes | Netlify Blob Store (`shapes`) | Runtime, no schema |
| Wikipedia articles | External HTTP API | Cached 60s via `revalidate` + tags |
| Form submissions | Netlify Forms | Platform-managed |

No relational database, no RLS, no migrations, no schema validation on blob payloads.

---

## 3. Security Assessment

### Findings

#### R1 — Unauthenticated Server Actions (Medium)

Blob upload, list, and get actions in `app/blobs/actions.js` are callable by any visitor. Upload gating relies solely on a client-visible feature flag:

```37:37:utils.js
export const uploadDisabled = process.env.NEXT_PUBLIC_DISABLE_UPLOADS?.toLowerCase() === "true";
```

`NEXT_PUBLIC_*` variables are exposed to the browser and are not a security boundary.

**Impact:** Blob store pollution, key overwrites, storage cost amplification if uploads are enabled.

#### R2 — Public Cache Revalidation Trigger (Medium)

Any visitor can submit the revalidation form on `/revalidation`, invoking `revalidateTag('randomWiki')` without authentication or rate limiting.

**Impact:** Unnecessary server work, Wikipedia API fetch amplification, degraded cache efficiency.

#### R3 — Missing Input Validation on Blob Data (Medium)

The codebase explicitly acknowledges this gap:

```9:14:app/blobs/actions.js
// Always be sanitizing data in real sites!
export async function uploadShapeAction({ parameters }) {
    if (uploadDisabled) throw new Error('Sorry, uploads are disabled');
    const key = parameters.name;
    await store().setJSON(key, parameters);
```

No schema validation, size limits, key sanitization, or rate limiting.

#### R4 — No Security Headers (Low)

`next.config.js` contains only `reactStrictMode: true`. No CSP, HSTS, `X-Frame-Options`, or `Permissions-Policy` headers are configured.

#### R5 — No Authentication or Authorization (High if production-bound)

No auth library, session management, RBAC, or protected routes. Acceptable for a demo; unacceptable for production user data.

#### R6 — Secrets Hygiene (Low — Positive)

- No `.env` files committed
- `.gitignore` excludes `.env*`
- No hardcoded API keys or secrets found in source
- Only env vars used: `CONTEXT` (Netlify, server-only) and `NEXT_PUBLIC_DISABLE_UPLOADS` (feature flag)

#### R7 — Markdown Rendering (Low)

`markdown-to-jsx` renders developer-controlled static content today. Risk increases if extended to user-generated content without sanitization.

#### R8 — Form Input Validation (Low)

Feedback form relies on HTML5 `required` only. Email field uses `type="text"` instead of `type="email"`. Netlify Forms handles server-side processing; primary risk is spam.

### Security Posture Summary

| Control | Status |
|---------|--------|
| Authentication | ❌ Not implemented |
| Authorization / RBAC | ❌ Not implemented |
| Input validation | ⚠️ Minimal |
| Rate limiting | ❌ Not implemented |
| Security headers | ❌ Not configured |
| Secrets in repo | ✅ None found |
| CORS exposure | ✅ N/A (same-origin) |

---

## 4. Dependency & Supply Chain Risks

### npm audit (2026-06-19)

```
16 vulnerabilities (5 moderate, 10 high, 1 critical)
```

| Package | Severity | Runtime exposure | Advisory |
|---------|----------|------------------|----------|
| **`next@15.1.6`** | **Critical** | **Production** | Dev-server origin verification, DoS via cache poisoning, image cache exhaustion, Server Components DoS ([GHSA-3h52-269p-cp9r](https://github.com/advisories/GHSA-3h52-269p-cp9r) and related) |
| ESLint / typescript-eslint chain | High | Dev only | `minimatch`, `glob`, `cross-spawn`, `flatted` |
| `yaml` | High | Dev only (transitive) | Stack overflow via nested YAML |
| `ajv`, `js-yaml` | Moderate | Dev only | ReDoS, prototype pollution |

**Critical finding:** `next@15.1.6` has multiple advisories. `npm audit fix` recommends upgrading to **`next@15.5.19`**.

**Recommendation:** Upgrade Next.js to ≥15.5.19 immediately; run `npm audit fix` for remaining dev dependency issues; evaluate ESLint 9 migration.

### Dependency Inventory (Production)

| Package | Purpose | Risk notes |
|---------|---------|------------|
| `next@15.1.6` | Framework | Track Next.js security advisories |
| `@netlify/blobs` | Blob storage | Platform-coupled |
| `markdown-to-jsx` | Markdown rendering | XSS risk if user content added |
| `bright` | Syntax highlighting | Low risk |
| `blobshape` | SVG generation | Low risk |
| `unique-names-generator` | Blob key naming | Low risk |

### Tooling Gaps

- ESLint **8.57.1** (EOL; ESLint 9+ recommended)
- No `engines` field in `package.json`
- Renovate configured via shared Netlify template (`renovate.json`) but no CI to gate updates
- No lockfile audit automation in pipeline

---

## 5. Reliability & Observability

### Error Handling Gaps

| Location | Behavior | Risk |
|----------|----------|------|
| `app/revalidation/page.jsx` | Wikipedia fetch has no try/catch or timeout | Page crash on API failure |
| `components/random-quote.jsx` | `catch` logs to console; silent UI failure | Poor UX |
| Server Actions | Throw on disabled upload only | No structured error responses |
| App-wide | No `error.jsx`, `loading.jsx`, or `not-found.jsx` | Unhandled error surfaces |

### Observability

- **Logging:** `console.log` only (server actions, blob list)
- **Monitoring:** No Sentry, Datadog, OpenTelemetry, or structured logging
- **Alerting:** None configured

### External Dependencies

| Service | Used by | Failure mode |
|---------|---------|--------------|
| Wikipedia API | `/revalidation` | Unhandled — page error |
| Google Fonts CDN | `globals.css` | Render-blocking; font fallback only |
| Netlify platform services | Blobs, Forms, Edge, CDN | Platform-managed availability |

---

## 6. Performance Assessment

### Bundle Analysis (Production Build)

| Route | First Load JS |
|-------|---------------|
| `/` | 110 kB |
| `/blobs` | 115 kB |
| `/image-cdn` | 119 kB |
| Shared chunks | 105 kB |

Bundle sizes are reasonable for a demo app.

### Performance Risks

| Finding | Severity | Details |
|---------|----------|---------|
| Client-side quote fetch waterfall | Low | Home page fetches after mount instead of server-side |
| Google Fonts via CSS `@import` | Low | Render-blocking; `next/font` preferred |
| Blob list full refetch on mutation | Low | Acceptable at demo scale; needs pagination at scale |
| Wikipedia fetch without timeout | Medium | Can block page render indefinitely |
| Missing static assets | Low | `corgi.jpg`, `noise.png` referenced but absent from `public/` |

### Positive Patterns

- `next/image` with responsive `sizes` on image CDN page
- Tag-based cache revalidation with 60s TTL
- Small dependency tree, no heavy charting libraries

---

## 7. Code Quality & Maintainability

### Strengths

- Clear server/client component boundaries (`'use client'` markers)
- Consistent component structure under `components/`
- Sensible Next.js caching primitives
- Upload disable flag for public demo safety
- ESLint passes with zero warnings
- Production build succeeds

### Weaknesses

| Signal | Location | Impact |
|--------|----------|--------|
| No TypeScript | Entire codebase | Reduced compile-time safety |
| Explicit TODO to sanitize | `app/blobs/actions.js` | Known unaddressed risk |
| Debug `console.log` | `actions.js`, `list.jsx` | Noise in production logs |
| README version mismatch | `README.md` vs `package.json` | Onboarding confusion |
| Missing assets | `public/images/` | Broken demo pages |
| `async` page with no await | `app/classics/page.jsx` | Minor inconsistency |
| No `.env.example` | Root | Undocumented configuration |

### TypeScript / Linting

- `jsconfig.json` sets `baseUrl` only — no strict checking
- ESLint: `next/core-web-vitals` with `@next/next/no-img-element` disabled
- Prettier config exists (`.prettierrc`) but not enforced in CI

---

## 8. Infrastructure & Deployment

### Platform Configuration

```1:3:netlify.toml
[build]
  publish = ".next"
  command = "npm run build"
```

- **Primary platform:** Netlify (requires Next Runtime v5)
- **No Vercel config** (`.vercel` gitignored, no `vercel.json`)
- **No Docker** configuration
- **No CI/CD** — no `.github/workflows/`, `.gitlab-ci.yml`, or equivalent

### Environment Variables

| Variable | Scope | Purpose |
|----------|-------|---------|
| `CONTEXT` | Server (Netlify-injected) | Build/deploy context detection |
| `NEXT_PUBLIC_DISABLE_UPLOADS` | Client-visible | Feature flag to disable blob uploads |

No `.env.example` documents these for contributors.

### Deployment Risk

Without CI gates, broken builds, lint failures, or dependency vulnerabilities can reach production undetected. Renovate is configured but updates are not validated automatically.

---

## 9. Testing

| Category | Status |
|----------|--------|
| Unit tests | ❌ None |
| Integration tests | ❌ None |
| E2E tests | ❌ None |
| Test framework | ❌ Not configured |
| CI test stage | ❌ None |
| Coverage | 0% |

**Risk:** Regressions in Server Actions, route handlers, and edge function routing would go undetected until manual testing or production failure.

---

## 10. Risk Register

| ID | Finding | Severity | Likelihood | Impact | Remediation |
|----|---------|----------|------------|--------|-------------|
| R1 | Unauthenticated blob Server Actions | Medium | High (if uploads on) | Storage abuse, data pollution | Add auth, rate limits, schema validation |
| R2 | Public `revalidateTag` trigger | Medium | Medium | Cache thrashing, API amplification | Protect with secret token or admin auth |
| R3 | No blob input sanitization | Medium | Medium | Data integrity, potential injection | Validate schema, constrain keys, size limits |
| R4 | No authentication layer | High* | Certain | Full public access to mutations | Implement auth before production use |
| R5 | Zero test coverage | Medium | High over time | Undetected regressions | Add smoke tests for routes and actions |
| R6 | `next@15.1.6` critical advisories | **High** | Medium | DoS, info exposure, cache poisoning | Upgrade to `next@15.5.19` |
| R6b | 15 additional npm audit issues | Medium | Medium | Supply chain risk in dev tooling | `npm audit fix`, ESLint 9 upgrade |
| R7 | No CI/CD pipeline | Low–Med | Medium | Broken deploys reach production | Add lint/build/test on push |
| R8 | Wikipedia fetch no error handling | Low–Med | Medium | Page crash on API outage | Add try/catch, timeout, fallback UI |
| R9 | Missing static assets | Low | High | Broken demo UX | Add `corgi.jpg`, fix `noise.png` reference |
| R10 | No security headers | Low | Low | Reduced defense-in-depth | Configure headers in `next.config.js` |
| R11 | No observability | Low–Med | Medium | Blind to production failures | Add error tracking and structured logging |
| R12 | README / code version drift | Low | Low | Contributor confusion | Update README to Next.js 15 |
| R13 | ESLint 8 (EOL) | Low | Low | Stale lint toolchain | Migrate to ESLint 9 |
| R14 | No TypeScript | Low–Med | Ongoing | Runtime type errors | Consider incremental TS adoption |

\*Severity is **High** only if this codebase is deployed as a production application without adding auth.

---

## 11. Remediation Roadmap

### Immediate (P1) — Before enabling user-generated content

1. **Upgrade Next.js to ≥15.5.19** to address critical advisories
2. Keep `NEXT_PUBLIC_DISABLE_UPLOADS=true` on public deployments
2. Add authentication to Server Actions (session or API key)
3. Validate and sanitize blob `parameters` (schema + max size + key whitelist)
4. Protect `revalidateTag` with a server-side secret or admin-only access

### Short-term (P2) — Production readiness

1. Add CI pipeline: `npm ci`, `npm run lint`, `npm run build`
2. Run `npm audit fix` and track remaining advisories
3. Add smoke tests for `/quotes/random`, blob actions, and edge routing
4. Add `error.jsx` and handle external API failures gracefully
5. Create `.env.example` documenting required variables

### Medium-term (P3) — Hardening

1. Configure security headers (CSP, HSTS, X-Frame-Options)
2. Add structured logging and error tracking (e.g., Sentry)
3. Migrate to ESLint 9 and consider TypeScript adoption
4. Fix missing assets and README version drift
5. Replace Google Fonts CSS import with `next/font`

---

## 12. Conclusion

This codebase is a **well-structured Netlify + Next.js demonstration starter** with a deliberately simple architecture. For its intended purpose — showcasing platform primitives — the risk profile is **low**, especially with uploads disabled.

The primary architectural risks emerge when this starter is **forked or extended for production** without adding authentication, input validation, testing, CI/CD, and observability. The three highest-priority gaps are unauthenticated Server Actions, missing input sanitization, and zero automated test coverage.

### Deployment Risk Matrix

| Scenario | Risk Level |
|----------|------------|
| Public demo (uploads disabled) | **Low** |
| Public demo (uploads enabled) | **Medium** |
| Production fork without hardening | **High** |
| Production with auth, validation, CI, monitoring | **Low–Medium** |

---

*Report generated by automated architecture audit. Next scheduled audit: daily (cron `0 4 * * *`).*
