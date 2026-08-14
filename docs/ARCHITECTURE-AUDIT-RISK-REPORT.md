# Architecture Audit & Risk Report

**Repository:** HairAudit/next-platform-starter (`next-netlify-platform-starter`)  
**Audit date:** 2026-08-14  
**Branch:** `cursor/architecture-audit-risk-report-296c`  
**Auditor:** Cursor Automation (daily cron `0 4 * * *`)  
**Scope:** Full architecture review — application structure, security posture, dependency health, operational readiness, and production-readiness gaps

---

## Executive Summary

This repository is a **Netlify + Next.js 15 App Router starter template** (~42 source files) demonstrating platform primitives (Blobs, Edge Functions, Image CDN, Forms, ISR). It is **not a production SaaS application** — there is no authentication, database, test suite, or CI/CD pipeline.

| Metric | Value |
|--------|-------|
| **Overall posture (as demo)** | Moderate |
| **Overall posture (if forked for production)** | High |
| **Critical risks** | 2 |
| **High risks** | 6 |
| **Medium risks** | 7 |
| **Low risks** | 6 |
| **npm audit** | 18 vulnerabilities (1 critical, 15 high, 2 moderate) |
| **Build status** | Pass (`npm run lint`, `npm run build`) |
| **Test coverage** | 0% (no test framework) |

### Delta from Previous Audit (2026-08-11)

| Area | Status |
|------|--------|
| Application source code | **Unchanged** — no commits to `main` since last audit |
| Risk register | **Stable** — same core risks; one new low-severity doc defect noted (L-06) |
| Dependency vulnerabilities | **Unchanged** — `next@15.1.6` still affected by critical RCE advisory |
| Static assets | **Verified present** — `corgi.jpg`, `noise.png` in `public/images/` |
| Build output | **Stable** — 11 routes, identical bundle sizes |

### Top 5 Immediate Actions

1. **Upgrade `next` from 15.1.6 to ≥15.5.21** — addresses CVSS 10.0 RCE (GHSA-9qr9-h5gf-34mp) and 16 other advisories
2. **Add authentication and authorization** to Server Actions (`uploadShapeAction`, `revalidateWiki`) before any production use
3. **Add input validation/sanitization** on blob uploads (schema validation, key allowlisting)
4. **Introduce CI/CD** with lint, build, and `npm audit` gates on every PR
5. **Add rate limiting** on public API routes and Server Actions

---

## Architecture Overview

### Tech Stack

| Layer | Technology |
|-------|------------|
| Framework | Next.js 15.1.6 (App Router) |
| UI | React 18.3.1, Tailwind CSS 3.4, daisyUI 4.12 |
| Language | JavaScript (no TypeScript) |
| Hosting | Netlify (Next Runtime v5) |
| Storage | Netlify Blobs (`shapes` store) |
| Edge | Netlify Edge Functions (geo-routing) |

### Directory Structure

```
app/                    # Pages, API routes, Server Actions
├── blobs/              # Blob store demo (CRUD via Server Actions)
├── classics/           # Netlify Forms demo
├── edge/               # Edge Function geo-routing demo
├── image-cdn/          # Netlify Image CDN demo
├── quotes/random/      # API Route Handler
└── revalidation/       # ISR / on-demand revalidation demo
components/             # Shared React components (11 files)
data/quotes.json        # Static movie quotes dataset
netlify/edge-functions/ # Geo-based URL rewrite
public/                 # Static assets + Netlify Forms stub
```

### Data Flow Diagram

```mermaid
flowchart TB
    subgraph Client["Browser"]
        RC[RandomQuote]
        FF[FeedbackForm]
        SE[ShapeEditor]
    end

    subgraph NextApp["Next.js App Router"]
        Pages[Server Components]
        SA[Server Actions]
        RH["GET /quotes/random"]
    end

    subgraph Netlify["Netlify Platform"]
        EF[Edge Function rewrite.js]
        Blobs[Blob store shapes]
        ImgCDN[Image CDN]
        Forms[Netlify Forms]
    end

    subgraph External["External"]
        Wiki[Wikipedia REST API]
        Quotes[data/quotes.json]
    end

    RC -->|fetch| RH
    RH --> Quotes
    FF -->|POST| Forms
    SE --> SA
    SA --> Blobs
    Pages --> Wiki
    EF -->|geo rewrite /edge| Pages
    Pages --> ImgCDN
```

### Architectural Patterns

| Pattern | Implementation |
|---------|----------------|
| **Rendering** | Server Components by default; Client Components for interactivity |
| **API** | Single Route Handler (`GET /quotes/random`) |
| **Mutations** | Server Actions (`app/blobs/actions.js`, inline in `revalidation/page.jsx`) |
| **Caching** | ISR with `revalidate` + `revalidateTag` |
| **State** | Local `useState` only — no global state library |
| **Auth** | None |
| **Database** | None (Blobs + static JSON) |
| **Middleware** | None (edge logic via Netlify Edge Functions) |

### External Integrations

| Service | Usage | Auth Required |
|---------|-------|---------------|
| Netlify Blobs | Shape storage | Platform-injected |
| Netlify Edge Functions | Geo routing at `/edge` | Platform-injected |
| Netlify Image CDN | `/.netlify/images` | Platform-injected |
| Netlify Forms | Feedback form | Platform-handled |
| Wikipedia REST API | Random article (revalidation demo) | None (public) |
| Google Fonts (Inter) | Typography | None |

### Environment Variables

| Variable | File | Purpose |
|----------|------|---------|
| `CONTEXT` | `utils.js:20` | Netlify build/deploy context (`dev`, `production`, etc.) |
| `NEXT_PUBLIC_DISABLE_UPLOADS` | `utils.js:37` | Client-readable upload kill switch |

No `.env.example` exists despite `.gitignore` allowing it.

---

## Risk Register

### Critical (2)

#### C-01: Next.js RCE via React Flight Protocol

| Field | Detail |
|-------|--------|
| **Severity** | Critical (CVSS 10.0) |
| **Advisory** | [GHSA-9qr9-h5gf-34mp](https://github.com/advisories/GHSA-9qr9-h5gf-34mp) |
| **Affected** | `next@15.1.6` (range: `>=15.1.0-canary.0 <15.1.9`) |
| **Impact** | Remote code execution via crafted React Server Component payloads |
| **Likelihood** | High on any internet-facing deployment |
| **Remediation** | Upgrade to `next@≥15.5.21` (also resolves 16 additional Next.js advisories) |
| **Files** | `package.json` |

#### C-02: Unauthenticated Server Actions with Write Access

| Field | Detail |
|-------|--------|
| **Severity** | Critical (for production use) |
| **Affected endpoints** | `uploadShapeAction`, `revalidateWiki` |
| **Impact** | Any anonymous user can write to Netlify Blobs or force cache invalidation |
| **Likelihood** | Certain — no auth checks exist |
| **Remediation** | Add session/auth middleware; validate caller identity before mutations |
| **Files** | `app/blobs/actions.js`, `app/revalidation/page.jsx` |

```9:16:app/blobs/actions.js
// Always be sanitizing data in real sites!
export async function uploadShapeAction({ parameters }) {
    if (uploadDisabled) throw new Error('Sorry, uploads are disabled');

    const key = parameters.name;
    await store().setJSON(key, parameters);
    console.log('Stored shape with parameters:', parameters, 'to key:', key);
}
```

---

### High (6)

#### H-01: No Input Validation on Blob Uploads

| Field | Detail |
|-------|--------|
| **Severity** | High |
| **Impact** | Arbitrary JSON stored with user-influenced keys; potential blob store pollution, storage exhaustion |
| **Note** | Code comment explicitly acknowledges missing sanitization |
| **Remediation** | Add Zod/schema validation; allowlist key format; cap blob size and count |
| **Files** | `app/blobs/actions.js`, `app/blobs/new-shape.jsx` |

#### H-02: No Rate Limiting on Public Endpoints

| Field | Detail |
|-------|--------|
| **Severity** | High |
| **Affected** | `/quotes/random`, all Server Actions, revalidation form |
| **Impact** | DoS via request flooding; blob store abuse; Wikipedia API quota exhaustion |
| **Remediation** | Netlify rate limiting, edge middleware, or upstream WAF rules |
| **Files** | `app/quotes/random/route.js`, `app/blobs/actions.js`, `app/revalidation/page.jsx` |

#### H-03: Transitive Dependency Vulnerabilities (15 high)

| Field | Detail |
|-------|--------|
| **Severity** | High |
| **Affected packages** | `brace-expansion`, `cross-spawn`, `flatted`, `glob`, `js-yaml`, `sharp`, `@typescript-eslint/*` (via eslint-config-next) |
| **Impact** | ReDoS, prototype pollution, memory exhaustion; `sharp` carries libvips CVEs in image pipeline |
| **Remediation** | `npm audit fix`; upgrade eslint-config-next with Next.js bump |
| **Files** | `package-lock.json` |

#### H-04: Next.js Cache Poisoning / DoS

| Field | Detail |
|-------|--------|
| **Severity** | High (CVSS 7.5) |
| **Advisory** | [GHSA-67rr-84xm-4c7r](https://github.com/advisories/GHSA-67rr-84xm-4c7r) |
| **Affected** | `next@15.1.6` (range: `>=15.0.4-canary.51 <15.1.8`) |
| **Impact** | Denial of service via cache poisoning |
| **Remediation** | Upgrade `next` to ≥15.5.21 |

#### H-05: Zero Test Coverage

| Field | Detail |
|-------|--------|
| **Severity** | High (for production forks) |
| **Impact** | Regressions undetected; no safety net for dependency upgrades or refactors |
| **Evidence** | No test files, no test script in `package.json`, no test framework in dependencies |
| **Remediation** | Add Vitest/Jest for unit tests; Playwright for E2E on critical flows |

#### H-06: No CI/CD Pipeline

| Field | Detail |
|-------|--------|
| **Severity** | High (for team/production use) |
| **Impact** | No automated lint, build, audit, or deploy gates |
| **Evidence** | No `.github/workflows/`, `.gitlab-ci.yml`, or equivalent |
| **Remediation** | Add GitHub Actions: `lint` → `build` → `npm audit --audit-level=high` |

---

### Medium (7)

#### M-01: Missing Error Boundaries

| Field | Detail |
|-------|--------|
| **Severity** | Medium |
| **Impact** | Unhandled client errors crash entire page subtree; poor UX |
| **Evidence** | No `error.js` or `loading.js` anywhere in `app/` |
| **Remediation** | Add route-level `error.js` and `loading.js` files |

#### M-02: Public Cache Revalidation Trigger

| Field | Detail |
|-------|--------|
| **Severity** | Medium |
| **Impact** | Anyone can POST to invalidate `randomWiki` cache tag, forcing Wikipedia fetches |
| **Files** | `app/revalidation/page.jsx` |
| **Remediation** | Protect with auth or signed webhook secret |

#### M-03: Missing `.env.example`

| Field | Detail |
|-------|--------|
| **Severity** | Medium |
| **Impact** | Environment variables (`CONTEXT`, `NEXT_PUBLIC_DISABLE_UPLOADS`) undocumented for new developers |
| **Evidence** | `.gitignore` allows `!.env.example` but file does not exist |
| **Remediation** | Create `.env.example` documenting all env vars |

#### M-04: No Security Headers Configuration

| Field | Detail |
|-------|--------|
| **Severity** | Medium |
| **Impact** | Relies entirely on Netlify defaults; no CSP, HSTS, X-Frame-Options customization |
| **Evidence** | `next.config.js` has only `reactStrictMode: true`; no `headers()` config |
| **Remediation** | Add security headers in `next.config.js` or `netlify.toml` |

#### M-05: Heavy Netlify Platform Coupling

| Field | Detail |
|-------|--------|
| **Severity** | Medium |
| **Impact** | Blobs, Edge Functions, Forms, Image CDN are platform-specific; migration to Vercel/AWS requires significant rework |
| **Files** | `app/blobs/actions.js`, `netlify/edge-functions/rewrite.js`, `components/feedback-form.jsx` |
| **Remediation** | Abstract platform primitives behind interfaces if portability is a goal |

#### M-06: Unvalidated Color Values in SVG Rendering

| Field | Detail |
|-------|--------|
| **Severity** | Medium |
| **Impact** | Stored blob parameters with crafted `colors` array render directly in SVG `stopColor` attributes |
| **Files** | `app/blobs/renderer.jsx`, `app/blobs/list.jsx` |
| **Remediation** | Validate colors against hex/rgb allowlist before rendering |

#### M-07: No TypeScript

| Field | Detail |
|-------|--------|
| **Severity** | Medium (for scaling) |
| **Impact** | No compile-time type safety; higher risk of runtime errors as codebase grows |
| **Remediation** | Incremental migration to TypeScript |

---

### Low (6)

#### L-01: README Version Drift

| Field | Detail |
|-------|--------|
| **Severity** | Low |
| **Impact** | README says "Next.js 14"; `package.json` has 15.1.6 |
| **Files** | `README.md`, `package.json` |

#### L-02: Console Logging in Server Actions

| Field | Detail |
|-------|--------|
| **Severity** | Low |
| **Impact** | `console.log` in production Server Action leaks blob data to logs |
| **Files** | `app/blobs/actions.js` |

#### L-03: Client Fetch Errors Silently Logged

| Field | Detail |
|-------|--------|
| **Severity** | Low |
| **Impact** | Failed quote fetch only logs to console; user sees perpetual "Loading..." |
| **Files** | `components/random-quote.jsx` |

#### L-04: Unused Component

| Field | Detail |
|-------|--------|
| **Severity** | Low |
| **Impact** | `components/cards-grid.jsx` exists but is not used |
| **Files** | `components/cards-grid.jsx`, `app/page.jsx` |

#### L-05: Client-Readable Upload Kill Switch

| Field | Detail |
|-------|--------|
| **Severity** | Low |
| **Impact** | `NEXT_PUBLIC_DISABLE_UPLOADS` is exposed to client; UI-only guard (server still checks) |
| **Files** | `utils.js` |

#### L-06: Broken Documentation Link in Context Alert

| Field | Detail |
|-------|--------|
| **Severity** | Low |
| **Impact** | Malformed markdown URL in Netlify CLI docs link (extra `"` character) |
| **Files** | `components/context-alert.jsx:7` |

---

## Dependency Health

### npm audit Summary (2026-08-14)

```
18 vulnerabilities (1 critical, 15 high, 2 moderate)
```

### Direct Dependency Risks

| Package | Current | Risk | Recommended |
|---------|---------|------|-------------|
| `next` | 15.1.6 | Critical RCE + 16 advisories | ≥15.5.21 |
| `react` | 18.3.1 | Indirect via Next.js | Upgrade with Next.js |
| `eslint` | 8.57.1 | EOL; transitive vulns | 9.x with flat config |
| `@netlify/blobs` | ^8.1.0 | Current | Monitor |

### Key Next.js Advisories on Current Version

| Advisory | Severity | Title |
|----------|----------|-------|
| GHSA-9qr9-h5gf-34mp | **Critical** | RCE in React flight protocol |
| GHSA-67rr-84xm-4c7r | High | DoS via cache poisoning |
| GHSA-g5qg-72qw-gw5v | Moderate | Cache key confusion (Image Optimization) |
| GHSA-xv57-4mr9-wg8v | Moderate | Content injection (Image Optimization) |
| GHSA-4342-x723-ch2f | Moderate | SSRF via middleware redirect |
| GHSA-w37m-7fhw-fmv9 | Moderate | Server Actions source code exposure |

---

## Security Posture Matrix

| Control | Status | Notes |
|---------|--------|-------|
| Authentication | ❌ Missing | All routes public |
| Authorization | ❌ Missing | Server Actions unprotected |
| Input validation | ❌ Missing | Acknowledged TODO in code |
| Rate limiting | ❌ Missing | All endpoints open |
| CSRF protection | ⚠️ Partial | Netlify Forms handles; Server Actions rely on Next.js origin checks |
| Security headers | ❌ Missing | No custom CSP/HSTS |
| Secrets management | ✅ OK | No hardcoded secrets; `.env*` gitignored |
| Dependency scanning | ❌ Missing | No CI audit gate |
| Error handling | ⚠️ Partial | No error boundaries; Wikipedia fetch lacks `response.ok` check |
| Logging/monitoring | ❌ Missing | Console.log only |

---

## Operational Readiness

| Capability | Status | Notes |
|------------|--------|-------|
| Build | ✅ Pass | `npm run build` succeeds (11 routes) |
| Lint | ✅ Pass | `npm run lint` — no warnings |
| Tests | ❌ None | No test framework or scripts |
| CI/CD | ❌ None | No pipeline configuration |
| Documentation | ⚠️ Partial | README exists; no `.env.example` |
| Static assets | ✅ Present | `corgi.jpg`, `noise.png` verified in `public/images/` |
| Local dev | ⚠️ Requires Netlify CLI | `netlify dev` on port 8888 for full platform features |
| Monitoring | ❌ None | No APM, error tracking, or alerting |
| Backup/DR | N/A | Stateless demo; Blobs are ephemeral |

---

## Build Output (2026-08-14)

```
Route (app)                              Size     First Load JS
┌ ○ /                                    691 B           110 kB
├ ○ /_not-found                          979 B           106 kB
├ ○ /blobs                               2.7 kB          115 kB
├ ○ /classics                            1.16 kB         110 kB
├ ○ /edge                                172 B           109 kB
├ ○ /edge/australia                      142 B           105 kB
├ ○ /edge/not-australia                  142 B           105 kB
├ ○ /image-cdn                           1.14 kB         119 kB
├ ƒ /quotes/random                       142 B           105 kB
└ ○ /revalidation                        338 B           106 kB
```

---

## Recommendations (Prioritized)

### P0 — Immediate (before any production exposure)

1. Upgrade `next` to ≥15.5.21 and run full regression
2. Add authentication to all Server Actions
3. Add input validation on blob uploads (Zod schema)

### P1 — Short-term (before team scaling)

4. Add GitHub Actions CI: lint → build → audit
5. Add Vitest unit tests for `utils.js`, `generator.js`, API route
6. Add `error.js` / `loading.js` boundaries
7. Create `.env.example`

### P2 — Medium-term (production hardening)

8. Add rate limiting (Netlify or edge middleware)
9. Configure security headers (CSP, HSTS, X-Frame-Options)
10. Add Playwright E2E tests for critical user flows
11. Migrate to TypeScript incrementally
12. Add error tracking (Sentry or similar)

### P3 — Long-term (if building a product)

13. Abstract Netlify primitives behind portable interfaces
14. Add proper database layer if persistent relational data needed
15. Implement observability (structured logging, metrics, tracing)

---

## Appendix: Files Reviewed

| Category | Files |
|----------|-------|
| Config | `package.json`, `next.config.js`, `netlify.toml`, `tailwind.config.js`, `.eslintrc.json`, `renovate.json` |
| Server Actions | `app/blobs/actions.js`, `app/revalidation/page.jsx` |
| API Routes | `app/quotes/random/route.js` |
| Client Components | `app/blobs/editor.jsx`, `app/blobs/new-shape.jsx`, `app/blobs/list.jsx`, `components/feedback-form.jsx`, `components/random-quote.jsx` |
| Edge | `netlify/edge-functions/rewrite.js` |
| Utils | `utils.js`, `app/blobs/generator.js`, `app/blobs/renderer.jsx` |

---

*This report is generated automatically by the daily architecture audit cron. Previous report: 2026-08-11 on branch `cursor/architecture-audit-risk-report-f598`.*
