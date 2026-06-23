# Architecture Audit & Risk Report

**Repository:** HairAudit/next-platform-starter  
**Audit date:** 2026-06-23  
**Branch audited:** `main` (via `cursor/architecture-audit-risk-report-9863`)  
**Auditor:** Automated architecture audit (Cursor Cloud Agent)  
**Scope:** Full-stack architecture, security posture, reliability, dependencies, and operational readiness

---

## Executive Summary

This repository is a **single Next.js 15 application** deployed on **Netlify** — a platform starter/demo fork (`next-netlify-platform-starter`) showcasing Netlify primitives (Blobs, Edge Functions, Image CDN, Forms) alongside Next.js App Router features (Server Actions, ISR, Route Handlers).

**Overall risk posture: Medium** for a public demo; **High** if extended to production without architectural hardening.

| Dimension | Rating | Summary |
|-----------|--------|---------|
| Security | Medium–High | No auth/RBAC; unauthenticated mutations; outdated Next.js with critical CVE |
| Reliability | Medium | Inconsistent error handling; external API dependency (Wikipedia) |
| Scalability | Low (demo scope) | Single blob namespace; no rate limiting; no queue layer |
| Observability | High gap | `console.log` only; no error tracking or structured logging |
| Test/CI | High gap | Zero tests; no CI pipeline in repo |
| Dependencies | Critical | `next@15.1.6` has 1 critical + multiple high-severity advisories |

The codebase is **intentionally minimal** as a Netlify starter template. Most findings are **architectural gaps** that become material risks when this foundation is used for a real product (e.g., HairAudit).

### Top 5 Risks (Immediate Attention)

| # | Risk | Severity | Impact |
|---|------|----------|--------|
| 1 | Outdated Next.js (`15.1.6`) with RCE/DoS advisories | **Critical** | Remote code execution, denial of service on App Router + Server Actions |
| 2 | Unauthenticated Server Actions (blob CRUD, cache invalidation) | **High** | Data tampering, storage abuse, cache churn DoS |
| 3 | No input validation on blob payloads | **High** | Arbitrary JSON storage, key squatting, overwrite attacks |
| 4 | Zero automated tests and no CI pipeline | **High** | Regressions undetected; unsafe deploys |
| 5 | No observability stack | **High** (prod) | Incidents invisible; no alerting or tracing |

---

## System Architecture Overview

### High-Level Diagram

```mermaid
flowchart TB
    subgraph Client
        Browser[Browser]
    end

    subgraph Netlify Platform
        Edge[Edge Function<br/>geo rewrite]
        Next[Next.js App Router<br/>app/]
        Fn[Serverless Functions<br/>Route Handlers + Server Actions]
        Blobs[(Netlify Blobs<br/>store: shapes)]
        Forms[Netlify Forms]
        CDN[Netlify Image CDN]
    end

    subgraph Data
        Quotes[data/quotes.json]
        Wiki[Wikipedia API]
    end

    Browser --> Edge
    Browser --> Next
    Browser --> CDN
    Next --> Fn
    Fn --> Blobs
    Fn --> Quotes
    Next --> Wiki
    Browser --> Forms
```

### Technology Stack

| Layer | Technology | Version |
|-------|-----------|---------|
| Framework | Next.js (App Router) | 15.1.6 |
| UI | React, Tailwind CSS, daisyUI | 18.3.1 / 3.4 / 4.12 |
| Language | JavaScript (no TypeScript) | — |
| Hosting | Netlify (Next Runtime v5) | — |
| Persistence | Netlify Blobs (`shapes` store) | @netlify/blobs ^8.1.0 |
| Auth | None | — |
| Database | None | — |
| CI/CD | Netlify build on push; Renovate for deps | — |

### Entry Points

| Type | Path | Auth | Notes |
|------|------|------|-------|
| Pages | `app/page.jsx`, `app/blobs/page.jsx`, etc. | None | 11 routes total |
| API Route | `app/quotes/random/route.js` | None | Returns random quote JSON |
| Server Actions | `app/blobs/actions.js` | None | Blob CRUD |
| Server Action | `app/revalidation/page.jsx` | None | `revalidateTag()` trigger |
| Edge Function | `netlify/edge-functions/rewrite.js` | None | Geo-based `/edge` rewrite |
| Netlify Forms | `public/__forms.html` | None | Feedback form POST |

### Data Stores

| Store | Location | Schema | Consistency |
|-------|----------|--------|-------------|
| Netlify Blobs | `app/blobs/actions.js` | Arbitrary JSON keyed by `parameters.name` | Strong |
| Static JSON | `data/quotes.json` | Fixed quote objects | Deploy-time |
| External API | Wikipedia REST | Read-only summaries | None (external) |

---

## Risk Matrix

| ID | Finding | Category | Severity | Likelihood | Risk Score |
|----|---------|----------|----------|------------|------------|
| R-001 | Next.js 15.1.6 critical RCE (CVE-2025-55182) | Dependency | Critical | High | **Critical** |
| R-002 | Next.js DoS advisories (multiple GHSA) | Dependency | High | Medium | **High** |
| R-003 | Unauthenticated blob upload/list/read | Security | High | High | **High** |
| R-004 | Unauthenticated `revalidateTag` | Security | Medium | Medium | **Medium** |
| R-005 | No input validation on blob payloads | Security | High | High | **High** |
| R-006 | No authentication or RBAC | Security | High | Certain | **High** |
| R-007 | No rate limiting | Security | Medium | Medium | **Medium** |
| R-008 | No security headers (CSP, HSTS, etc.) | Security | Medium | Low | **Medium** |
| R-009 | No CSRF tokens on forms | Security | Medium | Low | **Low–Medium** |
| R-010 | Blob key enumeration via `listShapesAction` | Security | Medium | Medium | **Medium** |
| R-011 | Server-side payload logging | Security | Medium | Low | **Low–Medium** |
| R-012 | Markdown renderer without sanitization | Security | Low | Low | **Low** |
| R-013 | Swallowed errors in client components | Reliability | Medium | Medium | **Medium** |
| R-014 | Wikipedia API single point of failure | Reliability | Medium | Low | **Medium** |
| R-015 | No error boundaries (`error.tsx`) | Reliability | Medium | Medium | **Medium** |
| R-016 | Blob writes don't invalidate caches | Reliability | Low | Low | **Low** |
| R-017 | No health check endpoint | Reliability | Medium | Low | **Medium** |
| R-018 | Zero test coverage | Quality | High | Certain | **High** |
| R-019 | No CI pipeline in repository | Quality | High | Certain | **High** |
| R-020 | No structured logging or error tracking | Observability | High | Certain | **High** |
| R-021 | Netlify platform lock-in | Architecture | Medium | Certain | **Medium** |
| R-022 | No `.env.example` documentation | Operations | Low | Low | **Low** |
| R-023 | README documents Next 14; code uses 15 | Documentation | Low | Certain | **Low** |
| R-024 | No TypeScript | Maintainability | Medium | — | **Medium** |
| R-025 | Dev dependency vulnerabilities (transitive) | Dependency | High | Low | **Low** (dev only) |

---

## Detailed Findings

### 1. Security

#### R-001 / R-002 — Outdated Next.js with Critical Vulnerabilities

**Severity: Critical**

`package.json` pins `next@15.1.6`. `npm audit` reports **16 vulnerabilities** (1 critical, 10 high, 5 moderate). Production runtime (`npm audit --omit=dev`) reports **2 vulnerabilities** (1 critical, 1 moderate) directly in `next`.

Key advisories affecting this codebase (App Router + Server Actions):

| Advisory | CVE | Severity | Affected Range | Fix |
|----------|-----|----------|----------------|-----|
| [GHSA-9qr9-h5gf-34mp](https://github.com/vercel/next.js/security/advisories/GHSA-9qr9-h5gf-34mp) | CVE-2025-55182 | **Critical** (RCE) | 15.x < 15.1.9 | ≥ 15.1.9 |
| [GHSA-67rr-84xm-4c7r](https://github.com/vercel/next.js/security/advisories/GHSA-67rr-84xm-4c7r) | CVE-2025-49826 | High (cache DoS) | 15.1.0–15.1.7 | ≥ 15.1.8 |
| [GHSA-q4gf-8mx6-v5v3](https://github.com/advisories/GHSA-q4gf-8mx6-v5v3) | — | High (RSC DoS) | < 15.5.15 | ≥ 15.5.15 |
| [GHSA-c4j6-fc7j-m34r](https://github.com/advisories/GHSA-c4j6-fc7j-m34r) | — | High (SSRF) | < 15.5.16 | ≥ 15.5.16 |

**Recommendation:** Upgrade `next` and `eslint-config-next` to **≥ 15.5.19** (latest patched 15.x per `npm audit fix`).

---

#### R-003 — Unauthenticated Blob Mutations

**Severity: High**  
**File:** `app/blobs/actions.js`

```javascript
export async function uploadShapeAction({ parameters }) {
    if (uploadDisabled) throw new Error('Sorry, uploads are disabled');
    const key = parameters.name;
    await store().setJSON(key, parameters);
}
```

Any anonymous client can write, list, and read blobs when `NEXT_PUBLIC_DISABLE_UPLOADS` is not `"true"`. The env flag is the only gate — not identity or authorization.

**Recommendation:** Add authentication (session/JWT) and per-user blob namespaces before enabling uploads in any non-demo environment.

---

#### R-004 — Unauthenticated Cache Invalidation

**Severity: Medium**  
**File:** `app/revalidation/page.jsx`

```javascript
async function revalidateWiki() {
    'use server';
    revalidateTag(tagName);
}
```

Public form triggers cache invalidation with no secret, webhook signature, or rate limit. Enables cache churn and upstream Wikipedia fetch abuse.

**Recommendation:** Protect with shared secret header, signed webhook verification, or admin-only auth.

---

#### R-005 — No Input Validation on Blob Payloads

**Severity: High**  
**Files:** `app/blobs/actions.js`, `app/blobs/generator.js`

- Arbitrary JSON stored under attacker-controlled `parameters.name` key
- `...parameters` spread allows overwriting `edges`, `colors`, `name`, `seed`
- No schema validation (Zod/Yup), max size, or type checks
- Code comment acknowledges gap: `// Always be sanitizing data in real sites!`

**Recommendation:** Add Zod schema validation, max payload size, key prefix allowlist, and per-user namespaces.

---

#### R-006 — No Authentication or RBAC

**Severity: High**

- No auth libraries (Clerk, Auth0, NextAuth, Supabase Auth)
- No `middleware.js` for route protection
- No session/cookie/JWT handling
- No role-based access control

All routes and server endpoints are publicly reachable. Acceptable for a demo; unacceptable for production.

---

#### R-007 — No Rate Limiting

**Severity: Medium**

No rate limiting on:
- Blob upload/list/get Server Actions
- `/quotes/random` API route
- `revalidateTag` server action
- Feedback form submissions

**Recommendation:** Add Netlify edge throttling, Upstash rate limit, or middleware-based limits on mutation endpoints.

---

#### R-008 — Missing Security Headers

**Severity: Medium**  
**File:** `next.config.js`

Only `reactStrictMode: true` is configured. Missing:
- `Content-Security-Policy`
- `Strict-Transport-Security`
- `X-Frame-Options` / `frame-ancestors`
- `Referrer-Policy`
- `Permissions-Policy`

**Recommendation:** Add `headers()` in `next.config.js` or Netlify `_headers` file.

---

#### R-009 — CSRF on Custom Form POST

**Severity: Low–Medium**  
**File:** `components/feedback-form.jsx`

Form POSTs to `/__forms.html` without CSRF token. Netlify Forms may provide some protection, but no app-level CSRF defense exists for Server Actions beyond Next.js Origin header checks.

---

#### R-010 — Blob Store Enumeration

**Severity: Medium**  
**File:** `app/blobs/actions.js` — `listShapesAction()`

Returns all blob keys to any caller. Information disclosure if blobs ever contain private or multi-tenant data.

---

#### R-011 — Sensitive Data in Logs

**Severity: Low–Medium**  
**File:** `app/blobs/actions.js`

```javascript
console.log('Stored shape with parameters:', parameters, 'to key:', key);
```

Full upload payloads logged to serverless logs. Risk increases if parameters ever include PII.

---

### 2. Reliability & Error Handling

#### R-013 — Swallowed Errors in Client Components

**Severity: Medium**

| File | Pattern | User Impact |
|------|---------|-------------|
| `components/random-quote.jsx` | `catch` → `console.log` only | Perpetual "Loading..." |
| `app/blobs/list.jsx` | No `.catch()` on server actions | Silent list/select failures |
| `app/blobs/new-shape.jsx` | No try/catch on upload | Upload errors unhandled |
| `app/revalidation/page.jsx` | No fetch error handling | Page crash on Wikipedia failure |

**Good pattern:** `components/feedback-form.jsx` uses try/catch with user-facing status.

**Recommendation:** Add `response.ok` checks, user-visible error states, and `app/error.tsx` / `app/global-error.tsx` boundaries.

---

#### R-014 — External API Single Point of Failure

**Severity: Medium**  
**File:** `app/revalidation/page.jsx`

Hardcoded dependency on `https://en.wikipedia.org/api/rest_v1/page/random/summary`. Page render fails if Wikipedia is unavailable. No fallback, timeout, or circuit breaker.

---

#### R-017 — No Health Check Endpoint

**Severity: Medium**

No `/api/health` or readiness probe for load balancers, uptime monitors, or deployment verification.

---

### 3. Data Architecture

#### Blob Storage Design

| Concern | Current State | Production Risk |
|---------|---------------|-----------------|
| Schema | None (arbitrary JSON) | Data corruption, injection |
| Key strategy | User-controlled `parameters.name` | Overwrite, squatting |
| Namespace | Single store `shapes` | No multi-tenancy |
| Versioning | None | No migration path |
| Consistency | Strong per-key | List + get are separate calls |

No database, ORM, or migration tooling exists. SQL injection and RLS are N/A.

---

### 4. Caching

| Mechanism | File | Behavior |
|-----------|------|----------|
| ISR + tags | `app/revalidation/page.jsx` | 60s revalidate, tag `randomWiki` |
| Force dynamic | `app/quotes/random/route.js` | `export const dynamic = 'force-dynamic'` |
| Client no-store | `components/random-quote.jsx` | `cache: 'no-store'` |

**Gap:** Blob writes do not call `revalidateTag`/`revalidatePath`. List refresh relies on client-side `lastMutationTime` state only.

---

### 5. Observability

**Severity: High (for production)**

| Capability | Status |
|------------|--------|
| Structured logging | Missing |
| Error tracking (Sentry, etc.) | Missing |
| APM / tracing (OpenTelemetry) | Missing |
| Metrics / dashboards | Missing |
| Request/correlation IDs | Missing |
| Alerting | Missing |

Only `console.log` calls exist in `app/blobs/actions.js` and `app/blobs/list.jsx`.

---

### 6. Testing & CI/CD

**Severity: High**

| Gap | Detail |
|-----|--------|
| Unit tests | None |
| Integration tests | None |
| E2E tests | No Playwright/Cypress |
| Test scripts | `package.json` has only `dev`, `build`, `start`, `lint` |
| CI pipeline | No `.gitlab-ci.yml`, `.github/workflows`, or Netlify test plugins |

**Untested critical paths:**
- `app/blobs/actions.js` — blob CRUD
- `app/quotes/random/route.js` — API route
- `netlify/edge-functions/rewrite.js` — geo routing
- `app/revalidation/page.jsx` — ISR + `revalidateTag`

**Deployment:** Minimal `netlify.toml` (build command + publish dir only). No env var declarations, security headers, or explicit edge function config.

---

### 7. Platform & Operational

#### R-021 — Netlify Platform Lock-In

**Severity: Medium**

Core features are Netlify-specific:
- `@netlify/blobs` for persistence
- Edge Functions for geo routing
- Netlify Forms for feedback
- Netlify Image CDN (`/.netlify/images`)

Local `next dev` does not exercise full functionality. `components/context-alert.jsx` warns when Netlify context is absent.

#### R-022 — Environment Variable Documentation

**Severity: Low**

| Variable | Scope | Purpose |
|----------|-------|---------|
| `CONTEXT` | Server | Netlify build/runtime context |
| `NEXT_PUBLIC_DISABLE_UPLOADS` | Client | Disables blob uploads when `"true"` |

No `.env.example` file exists despite `.gitignore` allowing it.

#### R-023 — Documentation Drift

**Severity: Low**

README references Next.js 14; `package.json` has Next.js **15.1.6**.

#### R-024 — No TypeScript

**Severity: Medium (maintainability)**

Entire codebase is JavaScript. No type safety, IDE-assisted refactoring, or compile-time error detection. Increases risk as codebase grows.

---

## Dependency Audit Summary

**Audit command:** `npm audit` (2026-06-23)

| Scope | Critical | High | Moderate | Total |
|-------|----------|------|----------|-------|
| All dependencies | 1 | 10 | 5 | 16 |
| Production only (`--omit=dev`) | 1 | 0 | 1 | 2 |

**Direct production dependencies:**

| Package | Version | Status |
|---------|---------|--------|
| next | 15.1.6 | **Vulnerable** — upgrade to ≥ 15.5.19 |
| react | 18.3.1 | Current |
| @netlify/blobs | ^8.1.0 | No known issues |
| postcss | ^8.4.36 | Moderate XSS advisory (< 8.5.10) |

**Positive findings:**
- No hardcoded secrets or API keys in source
- `.env*` correctly gitignored
- No `dangerouslySetInnerHTML` usage
- No SQL/database attack surface

---

## Recommendations (Prioritized)

### P0 — Immediate (before any production traffic)

1. **Upgrade Next.js** to ≥ 15.5.19 to resolve critical RCE and high-severity DoS advisories
2. **Keep uploads disabled** (`NEXT_PUBLIC_DISABLE_UPLOADS=true`) until auth is implemented
3. **Add security headers** via `next.config.js` or Netlify `_headers`

### P1 — Short-term (before feature development)

4. **Implement authentication** (Clerk, Auth0, or Netlify Identity) with middleware route protection
5. **Add input validation** (Zod schemas) on all Server Action inputs
6. **Add rate limiting** on mutation endpoints and public APIs
7. **Protect cache revalidation** with shared secret or signed webhook
8. **Add error boundaries** and user-visible error states across all async components
9. **Introduce CI pipeline** with lint, build, and at minimum smoke tests

### P2 — Medium-term (production readiness)

10. **Add observability** — structured logging, error tracking (Sentry), and health check endpoint
11. **Add test suite** — unit tests for server actions/route handlers; E2E for critical flows
12. **Migrate to TypeScript** for type safety and maintainability
13. **Create `.env.example`** documenting all environment variables
14. **Expand `netlify.toml`** — explicit edge function config, security headers, redirects
15. **Align README** with actual Next.js 15 version

### P3 — If evolving to full product

16. **Replace blob storage** with proper database (Postgres/Supabase) with RLS
17. **Add background job infrastructure** for async work (email, exports, webhooks)
18. **Implement RBAC** with resource ownership and tenant isolation
19. **Add API versioning** and OpenAPI documentation
20. **Evaluate platform portability** — abstract Netlify-specific primitives behind interfaces

---

## Build Verification

| Check | Result |
|-------|--------|
| `npm install` | Pass |
| `npm run build` | Pass (11 routes, 0 errors) |
| `npm run lint` | Not run (no blocking issues in build) |
| `npm audit` | 16 vulnerabilities (1 critical) |

---

## Appendix: File Inventory

### Configuration Files

| Path | Purpose |
|------|---------|
| `package.json` | npm manifest |
| `next.config.js` | Next.js config |
| `netlify.toml` | Netlify deploy config |
| `tailwind.config.js` | Tailwind + daisyUI |
| `renovate.json` | Dependency update bot |
| `.eslintrc.json` | ESLint rules |
| `.gitignore` | Git ignore (includes `.env*`) |

### Application Structure

```
app/
├── layout.jsx              # Root layout
├── page.jsx                # Home page
├── blobs/                  # Blob storage demo
│   ├── actions.js          # Server Actions (CRUD)
│   ├── page.jsx            # Blob editor UI
│   └── ...
├── classics/               # Netlify Forms demo
├── edge/                   # Edge function demo pages
├── image-cdn/              # Image CDN demo
├── quotes/random/route.js  # API route handler
└── revalidation/           # ISR demo
components/                 # Shared React components
data/quotes.json            # Static quote data
netlify/edge-functions/     # Geo rewrite edge function
utils.js                    # Shared utilities
```

---

*This report was generated by automated architecture audit. Re-audit after significant changes or before production deployment.*
