# Architecture Audit & Risk Report

**Repository:** HairAudit/next-platform-starter (`next-netlify-platform-starter`)  
**Audit date:** 2026-07-19  
**Branch audited:** `main` @ `29734af`  
**Auditor:** Cursor Cloud Agent (daily cron `0 4 * * *`)  
**Report branch:** `cursor/architecture-audit-risk-report-e350`

---

## Executive Summary

This repository is a **Netlify + Next.js 15 App Router demo/starter template** (~1,147 lines of application source). It showcases Netlify Core Primitives (Edge Functions, Blob Store, Image CDN, Forms, Server Actions) and is **not designed as a production SaaS application**.

| Metric | Value |
|--------|-------|
| **Overall risk posture** | **Moderate** for demo use; **High** if reused for production |
| **Critical findings** | 2 |
| **High findings** | 5 |
| **Medium findings** | 7 |
| **Low findings** | 3 |
| **Informational** | 6 |
| **Build status** | ✅ Passed (`npm run build`) |
| **Lint status** | ✅ Passed (`npm run lint`) |
| **Dependency audit** | ⚠️ 16 vulnerabilities (1 critical, 10 high, 5 moderate) |

### Top 5 Risks

| # | Risk | Severity | Status |
|---|------|----------|--------|
| 1 | Unauthenticated Server Actions (`uploadShapeAction`, `revalidateWiki`) | Critical | Open |
| 2 | `next@15.1.6` — 20+ known CVEs including RCE, SSRF, cache poisoning | Critical | Open |
| 3 | No input sanitization on blob uploads | High | Open |
| 4 | Zero automated tests and no CI/CD pipeline | High | Open |
| 5 | `/revalidation` build-time dependency on external Wikipedia API (flaky) | High | Open (build passed today) |

### Change Since Last Audit (2026-07-18)

- **No code changes** on `main` since prior audit.
- Build passed again (12th consecutive day).
- All risk findings remain unchanged.
- Underlying fragility of Wikipedia fetch at prerender persists.

---

## 1. System Architecture

### 1.1 Technology Stack

| Layer | Technology | Version |
|-------|-----------|---------|
| Framework | Next.js (App Router) | 15.1.6 |
| UI | React | 18.3.1 |
| Styling | Tailwind CSS + daisyUI | 3.4.x / 4.12.x |
| Hosting | Netlify (Next Runtime v5) | — |
| Storage | @netlify/blobs | ^8.1.0 |
| Language | JavaScript (no TypeScript) | — |

### 1.2 Deployment Topology

```
┌─────────────────────────────────────────────────────────────┐
│                        Netlify CDN                          │
├─────────────────────────────────────────────────────────────┤
│  Static Pages (SSG)     │  Serverless Functions             │
│  /, /blobs, /classics   │  Server Actions (blobs, reval)    │
│  /edge, /image-cdn      │  Route Handler (/quotes/random)     │
│  /revalidation          │                                   │
├─────────────────────────────────────────────────────────────┤
│  Edge Functions         │  Netlify Primitives               │
│  /edge → geo rewrite    │  Blob Store, Image CDN, Forms     │
└─────────────────────────────────────────────────────────────┘
                              │
                    ┌─────────┴─────────┐
                    │ External APIs     │
                    │ Wikipedia REST API│
                    └───────────────────┘
```

### 1.3 Route Inventory

| Route | Rendering | External Deps | Mutations |
|-------|-----------|---------------|-----------|
| `/` | Static (SSG) | Client fetch → `/quotes/random` | None |
| `/revalidation` | Static + cached fetch | Wikipedia API | `revalidateTag` (Server Action) |
| `/image-cdn` | Static | Netlify Image CDN | None |
| `/edge` | Static + Edge rewrite | Netlify geo context | None |
| `/edge/australia`, `/edge/not-australia` | Static | — | None |
| `/blobs` | Static shell + client hydration | Netlify Blob Store | `uploadShapeAction` (Server Action) |
| `/classics` | Static | Netlify Forms | Client form POST |
| `/quotes/random` | Dynamic (`force-dynamic`) | Local JSON | None |

### 1.4 Data Flow — Blob Store

```
Client (NewShape) → uploadShapeAction() → @netlify/blobs (store: "shapes")
                                              ↓
Client (StoredBlobsList) ← listShapesAction() / getShapeAction()
```

**Concern:** No authentication, authorization, or input validation on any blob operation.

### 1.5 Data Flow — Cache Revalidation

```
Build/Request → fetch(Wikipedia) with tag "randomWiki" + revalidate: 60s
User click → revalidateWiki() Server Action → revalidateTag("randomWiki")
```

**Concern:** Any visitor can trigger cache invalidation via unauthenticated Server Action.

---

## 2. Security Assessment

### 2.1 Authentication & Authorization

| Control | Present | Notes |
|---------|---------|-------|
| User authentication | ❌ | None |
| API authentication | ❌ | Server Actions are public |
| Role-based access | ❌ | — |
| Session management | ❌ | — |
| CSRF protection | ⚠️ | Next.js Server Actions have built-in origin checks, but no additional hardening |

### 2.2 Input Validation & Sanitization

| Surface | Validation | Risk |
|---------|-----------|------|
| `uploadShapeAction({ parameters })` | None | Arbitrary JSON stored under user-controlled key (`parameters.name`) |
| `getShapeAction({ keyName })` | None | Key enumeration via `listShapesAction` |
| `revalidateWiki()` | None | Unauthenticated cache invalidation |
| Netlify Forms (`/classics`) | Netlify-side | Spam/abuse possible without honeypot or CAPTCHA |
| Markdown rendering | `markdown-to-jsx` | Static author-controlled content only; low XSS risk |

The codebase explicitly acknowledges the gap:

```9:10:app/blobs/actions.js
// Always be sanitizing data in real sites!
export async function uploadShapeAction({ parameters }) {
```

### 2.3 Security Headers & Middleware

| Control | Present |
|---------|---------|
| `middleware.js` | ❌ |
| Content-Security-Policy | ❌ |
| HSTS | ❌ (Netlify may add at platform level) |
| X-Frame-Options | ❌ |
| Rate limiting | ❌ |

### 2.4 Secrets & Configuration

| Item | Status |
|------|--------|
| `.env*` in `.gitignore` | ✅ |
| `.env.example` | ❌ Missing |
| Hardcoded secrets | ✅ None found |
| `NEXT_PUBLIC_DISABLE_UPLOADS` | Client-visible env flag for upload gating only |

---

## 3. Dependency & Supply Chain

### 3.1 npm audit Summary

```
16 vulnerabilities (5 moderate, 10 high, 1 critical)
```

| Package | Severity | Key Issues |
|---------|----------|------------|
| **next@15.1.6** | **Critical** | RCE (React flight protocol), SSRF (middleware redirects), cache poisoning, Server Action source exposure, DoS (Server Components), authorization bypass |
| postcss (via next) | Moderate | XSS via unescaped `</style>` |
| @typescript-eslint/* (transitive) | High | ReDoS via minimatch |
| cross-spawn, flatted, glob, minimatch, picomatch | High | ReDoS, prototype pollution, command injection |
| ajv, brace-expansion, js-yaml, yaml | Moderate | ReDoS, prototype pollution |

**Remediation:** Upgrade `next` and `eslint-config-next` to **≥15.5.20** (per `npm audit fix --force` recommendation).

### 3.2 Dependency Management

- **Renovate** configured via `renovate.json` (extends `netlify-templates/renovate-config`).
- Direct dependencies are minimal (9 runtime, 6 dev).
- No lockfile integrity verification in CI (no CI exists).

---

## 4. Reliability & Operations

### 4.1 Build Verification (2026-07-19)

| Check | Result |
|-------|--------|
| `npm run build` | ✅ Success — 11 static pages generated |
| `npm run lint` | ✅ No warnings or errors |
| Static asset `public/images/corgi.jpg` | ✅ Present (587 KB) |

### 4.2 External Dependency Risk — Wikipedia API

The `/revalidation` page fetches `https://en.wikipedia.org/api/rest_v1/page/random/summary` at **build/prerender time**. This has historically caused intermittent build failures (last known failure: 2026-07-06; passed 2026-07-07 through 2026-07-19).

**Impact:** CI/CD or deploy pipeline failure when Wikipedia is unreachable or rate-limits.

**Recommendation:** Move fetch to runtime with `export const dynamic = 'force-dynamic'` or add build-time error handling / fallback content.

### 4.3 Observability

| Capability | Present |
|-----------|---------|
| Structured logging | ❌ (`console.log` only) |
| Error tracking (Sentry, etc.) | ❌ |
| APM / performance monitoring | ❌ |
| Health check endpoint | ❌ |
| Error boundaries (React) | ❌ |

### 4.4 CI/CD

| Capability | Present |
|-----------|---------|
| GitHub Actions / GitLab CI | ❌ |
| Automated tests on PR | ❌ |
| Automated dependency scanning | ❌ |
| Preview deployments | ⚠️ Netlify default (if connected) |

---

## 5. Code Quality & Maintainability

### 5.1 Testing

- **Unit tests:** 0
- **Integration tests:** 0
- **E2E tests:** 0
- **Test framework:** Not configured

### 5.2 Type Safety

- JavaScript only (`jsconfig.json` present, no `tsconfig.json`).
- No runtime schema validation (Zod, Yup, etc.).

### 5.3 Documentation Accuracy

- README references "Next.js 14" but `package.json` specifies **Next.js 15.1.6**.
- Code comments in `app/blobs/page.jsx` contain outdated example (`getStore('shapes')` vs actual `getStore({ name: 'shapes', consistency: 'strong' })`).

### 5.4 Code Smells

| Location | Issue |
|----------|-------|
| `app/blobs/actions.js:15` | `console.log` with full parameters in production |
| `app/blobs/list.jsx:13` | `console.log('Fetching keys...')` |
| `components/feedback-form.jsx:84` | `ErrorIcon(success)` — unused/misnamed parameter |
| `components/random-quote.jsx` | Errors swallowed silently (`console.log` only) |

---

## 6. Detailed Risk Register

### Critical

| ID | Finding | Impact | Likelihood | Recommendation |
|----|---------|--------|------------|----------------|
| **C-01** | Unauthenticated Server Actions | Unauthorized blob writes, cache invalidation, resource abuse | High (if deployed publicly) | Add authentication middleware; protect mutations with session/API key validation |
| **C-02** | `next@15.1.6` critical CVEs | RCE, SSRF, cache poisoning, source code exposure | Medium | Upgrade to `next@≥15.5.20` immediately |

### High

| ID | Finding | Impact | Likelihood | Recommendation |
|----|---------|--------|------------|----------------|
| **H-01** | No blob input sanitization | Store pollution, potential key collision/abuse | High | Validate/sanitize `parameters`; enforce key naming; size limits |
| **H-02** | Unauthenticated `revalidateTag` | Cache invalidation DoS, increased origin load | Medium | Protect with auth or signed webhook secret |
| **H-03** | Zero test coverage | Regressions undetected | High | Add unit tests for actions, generator; E2E for critical flows |
| **H-04** | No CI/CD pipeline | Broken builds reach production | Medium | Add GitHub Actions: lint, build, audit |
| **H-05** | Wikipedia API at build time | Deploy failures on external outage | Low–Medium | Defer fetch to runtime or add retry/fallback |

### Medium

| ID | Finding | Impact | Recommendation |
|----|---------|--------|----------------|
| **M-01** | No security headers | XSS/clickjacking exposure | Configure headers in `netlify.toml` or `next.config.js` |
| **M-02** | No rate limiting | Abuse of Server Actions and route handlers | Add Netlify rate limiting or edge middleware |
| **M-03** | No React error boundaries | Unhandled errors crash page sections | Add `error.jsx` boundaries per route segment |
| **M-04** | Transitive dev dependency vulns | Supply chain risk in dev tooling | Update eslint-config-next; run `npm audit fix` |
| **M-05** | No observability | Incidents undetected | Integrate error tracking and structured logging |
| **M-06** | README version mismatch | Developer confusion | Update README to reflect Next.js 15 |
| **M-07** | No `middleware.js` | No centralized request filtering | Add middleware for auth, headers, geo restrictions |

### Low

| ID | Finding | Recommendation |
|----|---------|----------------|
| **L-01** | `console.log` in server/client code | Remove or replace with structured logger |
| **L-02** | Missing `.env.example` | Document `NEXT_PUBLIC_DISABLE_UPLOADS`, `CONTEXT` |
| **L-03** | Outdated browserslist DB | Run `npx update-browserslist-db@latest` |

### Informational

| ID | Finding |
|----|---------|
| **I-01** | No database — blob store is sole persistence |
| **I-02** | No authentication system by design (demo template) |
| **I-03** | Renovate configured but major Next.js upgrade pending |
| **I-04** | Random quote fetch fails silently in UI |
| **I-05** | Upload disable is env-flag only, not server-enforced when flag absent |
| **I-06** | Netlify Forms require manual enablement in Netlify UI |

---

## 7. Compliance & Data Considerations

| Topic | Status |
|-------|--------|
| PII collection | Minimal (optional email in feedback form via Netlify Forms) |
| Data retention policy | Not documented |
| GDPR/privacy policy | Not present |
| Blob store data classification | User-generated shape parameters (non-sensitive demo data) |

---

## 8. Recommendations by Priority

### Immediate (this week)

1. **Upgrade Next.js** to ≥15.5.20 to resolve critical CVEs.
2. **Add CI pipeline** with `npm run lint`, `npm run build`, and `npm audit --audit-level=high`.
3. **Authenticate Server Actions** or disable mutations in public deployments.

### Short-term (this month)

4. Add input validation to blob upload actions (schema + size limits).
5. Move Wikipedia fetch off the build path or add fallback.
6. Add security headers via `netlify.toml` `[[headers]]` block.
7. Create `.env.example` documenting environment variables.

### Medium-term

8. Introduce TypeScript for type safety on Server Actions and API routes.
9. Add unit and integration tests (Vitest + Playwright).
10. Integrate error tracking (Sentry or Netlify observability).
11. Add `error.jsx` and `loading.jsx` route segments.

---

## 9. Architecture Diagram — Component Map

```
app/
├── layout.jsx          → Root layout (Header, Footer)
├── page.jsx            → Home (static + client quote fetch)
├── revalidation/       → Cache demo (Server Action + Wikipedia)
├── image-cdn/          → next/image + Netlify CDN demo
├── edge/               → Edge Function geo routing demo
├── blobs/              → Blob store CRUD via Server Actions ⚠️
│   ├── actions.js      → uploadShapeAction, listShapesAction, getShapeAction
│   ├── editor.jsx      → Client orchestrator
│   └── generator.js    → Shape parameter generation
├── classics/           → Netlify Forms demo
└── quotes/random/      → Dynamic route handler

netlify/
└── edge-functions/
    └── rewrite.js      → Geo-based /edge rewrite

components/             → Shared UI (markdown, forms, cards, alerts)
utils.js                → Netlify context, naming helpers
data/quotes.json        → Static quote dataset
```

---

## 10. Audit Methodology

This audit included:

- Full source tree review (77 tracked files, ~1,147 LOC application code)
- Dependency analysis (`npm audit`)
- Production build verification (`npm run build`)
- Lint verification (`npm run lint`)
- Configuration review (`next.config.js`, `netlify.toml`, `renovate.json`)
- Security pattern search (auth, middleware, CSP, secrets)
- Comparison against prior audit (2026-07-18)

---

## 11. Sign-off

| Field | Value |
|-------|-------|
| **Risk posture** | Moderate (demo) / High (production reuse) |
| **Build health** | ✅ Healthy (12 consecutive passing days) |
| **Action required** | Yes — critical dependency upgrade and Server Action hardening |
| **Next audit** | 2026-07-20 (daily cron) |

---

*This report is generated automatically by the Cursor Cloud Agent architecture audit automation. Findings reflect the state of `main` at audit time and do not modify application code.*
