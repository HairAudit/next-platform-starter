# Architecture Audit & Risk Report

**Repository:** [HairAudit/next-platform-starter](https://github.com/HairAudit/next-platform-starter)  
**Audit date:** 2026-07-22  
**Branch audited:** `main` @ `29734af`  
**Auditor:** Cursor Automation (daily cron)  
**Report version:** 2026-07-22-3d5d

---

## Executive Summary

This repository is a **Netlify + Next.js 15 App Router demo/starter** (~1,107 LOC across 31 source files). It showcases Netlify platform primitives: Blob Store, Edge Functions, Image CDN, Forms, and on-demand cache revalidation. It is **not a production SaaS** — there is no authentication, database, observability stack, or CI/CD pipeline.

| Metric | Value |
|--------|-------|
| **Overall posture (as demo)** | Moderate |
| **Overall posture (if reused for production)** | **High risk** |
| **Critical findings** | 2 |
| **High findings** | 5 |
| **Medium findings** | 7 |
| **Low findings** | 3 |
| **Informational** | 6 |
| **Build status** | ✅ Pass (15th consecutive day; underlying fragility remains — see C-02) |
| **Lint status** | ✅ Pass |
| **npm audit** | 17 vulnerabilities (1 critical, 13 high, 3 moderate) |
| **Test coverage** | 0% (no tests) |

### Top 5 Risks Requiring Action

1. **C-01** — `next@15.1.6` carries multiple critical CVEs including RCE (CVSS 10.0) and middleware auth bypass (CVSS 9.1). Upgrade to **≥ 15.5.20**.
2. **H-01** — Unauthenticated Server Actions expose blob write/read and cache invalidation to any visitor.
3. **H-02** — Blob uploads accept unsanitized, client-controlled keys and JSON payloads (key collision / store pollution).
4. **C-02** — `/revalidation` prerender depends on live Wikipedia API with no error handling; build failed 2026-07-06, passed 2026-07-07 through 2026-07-22.
5. **H-03** — Zero automated testing and no CI/CD; regressions and vulnerabilities go undetected.

---

## System Architecture

```mermaid
flowchart TB
    subgraph Client["Browser"]
        UI[React Client Components]
    end

    subgraph Netlify["Netlify Platform"]
        EF[Edge Function<br/>/edge geo rewrite]
        SF[Serverless Functions<br/>Route Handlers + Server Actions]
        BS[(Blob Store<br/>shapes)]
        IC[Image CDN]
        NF[Netlify Forms]
    end

    subgraph External["External Services"]
        Wiki[Wikipedia REST API]
    end

    UI -->|fetch /quotes/random| SF
    UI -->|Server Actions| SF
    UI -->|POST /__forms.html| NF
    UI -->|/.netlify/images| IC
    SF --> BS
    SF --> Wiki
    EF -->|geo redirect| UI
```

### Component Inventory

| Layer | Technology | Notes |
|-------|-----------|-------|
| Framework | Next.js 15.1.6 (App Router) | Server Components, Server Actions, Route Handlers |
| UI | React 18.3, Tailwind 3.4, daisyUI 4.12 | Client/server component split |
| Hosting | Netlify (Runtime v5) | `netlify.toml` — build only, no headers/plugins |
| Storage | `@netlify/blobs` | Single store `shapes`, strong consistency |
| Edge | `netlify/edge-functions/rewrite.js` | Geo-based URL rewrite for `/edge` |
| Data | `data/quotes.json` (static) | 100 movie quotes, bundled at build |
| Dependency mgmt | Renovate (Netlify template config) | No Dependabot / no CI gate |

### Route Map

| Route | Type | Mutations | Auth |
|-------|------|-----------|------|
| `/` | Server + Client | None | N/A |
| `/blobs` | Server + Client | Blob CRUD via Server Actions | ❌ None |
| `/revalidation` | Server + Client | `revalidateTag('randomWiki')` | ❌ None |
| `/quotes/random` | Route Handler (GET) | None | N/A |
| `/classics` | Server + Client | Netlify Forms POST | Netlify-managed |
| `/edge/*` | Edge Function rewrite | None | N/A |
| `/image-cdn` | Server + Client | None | N/A |

---

## Risk Register

### Critical

#### C-01 — Outdated Next.js with Critical CVEs

| Field | Detail |
|-------|--------|
| **Severity** | Critical |
| **Component** | `package.json` → `next@15.1.6` |
| **Impact** | Remote code execution, authorization bypass, SSRF, DoS |
| **Likelihood** | High (public-facing, Server Actions enabled) |

`npm audit` reports **17 vulnerabilities**, with `next` as the critical direct dependency. Notable advisories affecting this version:

| Advisory | Severity | CVSS | Title |
|----------|----------|------|-------|
| [GHSA-9qr9-h5gf-34mp](https://github.com/advisories/GHSA-9qr9-h5gf-34mp) | Critical | 10.0 | RCE in React flight protocol |
| [GHSA-f82v-jwr5-mffw](https://github.com/advisories/GHSA-f82v-jwr5-mffw) | Critical | 9.1 | Authorization bypass in middleware |
| [GHSA-c4j6-fc7j-m34r](https://github.com/advisories/GHSA-c4j6-fc7j-m34r) | High | 8.6 | SSRF via WebSocket upgrades |
| [GHSA-67rr-84xm-4c7r](https://github.com/advisories/GHSA-67rr-84xm-4c7r) | High | 7.5 | DoS via cache poisoning |
| [GHSA-w37m-7fhw-fmv9](https://github.com/advisories/GHSA-w37m-7fhw-fmv9) | Moderate | 5.3 | Server Actions source code exposure |

New transitive advisories surfaced since prior audit include `sharp` (libvips CVEs) and `postcss` (XSS in CSS stringify), both resolvable via Next.js upgrade.

**Remediation:** Upgrade `next` and `eslint-config-next` to **≥ 15.5.20**. Run `npm audit fix` for transitive deps. Add CI gate blocking merges on critical/high advisories.

---

#### C-02 — Flaky Build: External API at Prerender Without Resilience

| Field | Detail |
|-------|--------|
| **Severity** | Critical (for deploy reliability) |
| **Component** | `app/revalidation/page.jsx` |
| **Impact** | Intermittent `npm run build` failures; Netlify deploys may fail unpredictably |
| **Likelihood** | Confirmed intermittent — failed 2026-07-06; passed 2026-07-07 through 2026-07-22 |

```
Error occurred prerendering page "/revalidation"
SyntaxError: Unexpected token '<', "<!DOCTYPE "... is not valid JSON
```

`RandomWikiArticle` fetches `https://en.wikipedia.org/api/rest_v1/page/random/summary` during static generation without:
- Response status checking
- Content-type validation
- Fallback content on failure
- `export const dynamic = 'force-dynamic'` to skip prerender

Wikipedia intermittently returns HTML (rate-limit/block page) instead of JSON. Build outcome depends on external service availability at build time.

**Remediation:** Add error handling; mark page `dynamic = 'force-dynamic'` or use `fetch` with `{ cache: 'no-store' }` and graceful degradation. Consider mocking in CI.

---

### High

#### H-01 — Unauthenticated Server Actions

| Field | Detail |
|-------|--------|
| **Severity** | High (production) / Low (demo) |
| **Component** | `app/blobs/actions.js`, `app/revalidation/page.jsx` |
| **Impact** | Unauthorized writes, reads, cache invalidation, resource exhaustion |

All Server Actions are publicly callable with no session, API key, or CSRF token:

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

Upload disable is env-gated (`NEXT_PUBLIC_DISABLE_UPLOADS`) but list/read/revalidate remain open.

**Remediation:** Add authentication middleware, signed action tokens, or Netlify Identity. Rate-limit mutations. Restrict `revalidateTag` to authenticated webhooks.

---

#### H-02 — No Blob Input Sanitization or Validation

| Field | Detail |
|-------|--------|
| **Severity** | High |
| **Component** | `app/blobs/actions.js` |
| **Impact** | Key collision/overwrite, unbounded store growth, potential injection |

The code itself acknowledges the gap:

```9:14:app/blobs/actions.js
// Always be sanitizing data in real sites!
export async function uploadShapeAction({ parameters }) {
    if (uploadDisabled) throw new Error('Sorry, uploads are disabled');

    const key = parameters.name;
```

Issues:
- Client fully controls `parameters.name` (blob key) — can overwrite existing objects
- No schema validation on `parameters` shape/size
- No max blob count or per-IP quota
- `getShapeAction` accepts arbitrary `keyName` without authorization

**Remediation:** Server-side schema validation (zod), server-generated keys, size limits, allowlist for parameter fields.

---

#### H-03 — No CI/CD Pipeline

| Field | Detail |
|-------|--------|
| **Severity** | High |
| **Component** | Repository root |
| **Impact** | Broken builds, vulnerable deps, and lint regressions ship silently |

No `.github/workflows/`, `.gitlab-ci.yml`, or Netlify build plugins for quality gates. Renovate opens PRs but nothing enforces green builds.

**Remediation:** Add CI running `npm ci`, `npm run lint`, `npm run build`, `npm audit --audit-level=high`.

---

#### H-04 — Zero Test Coverage

| Field | Detail |
|-------|--------|
| **Severity** | High |
| **Component** | Entire codebase |
| **Impact** | No regression safety net for Server Actions, generators, or API routes |

No unit, integration, or e2e tests. No testing framework in `package.json`.

**Remediation:** Add Vitest/Jest for `generator.js` and `actions.js`; Playwright for critical flows.

---

#### H-05 — Transitive Dependency Vulnerabilities (13 High)

| Field | Detail |
|-------|--------|
| **Severity** | High |
| **Component** | `node_modules` (eslint toolchain, minimatch, cross-spawn, sharp) |
| **Impact** | ReDoS in dev tooling; image processing CVEs in `sharp`; supply-chain exposure |

Affected packages include `@typescript-eslint/*`, `minimatch`, `cross-spawn`, `glob`, `picomatch`, and `sharp` (libvips CVEs via Next.js image pipeline). Primarily dev-time risk for eslint chain; `sharp` affects image optimization at build/runtime.

**Remediation:** `npm audit fix`; upgrade Next.js to pull patched `sharp`/`postcss`; regenerate lockfile; enable Renovate automerge for patch/minor security updates.

---

### Medium

#### M-01 — No Security Headers

| Field | Detail |
|-------|--------|
| **Severity** | Medium |
| **Component** | `netlify.toml`, deployment config |
| **Impact** | Missing CSP, HSTS, X-Frame-Options, etc. |

No `_headers` file or `netlify.toml` header configuration.

**Remediation:** Add `public/_headers` with CSP, HSTS, `X-Content-Type-Options`, `Referrer-Policy`.

---

#### M-02 — No Environment Variable Documentation

| Field | Detail |
|-------|--------|
| **Severity** | Medium |
| **Component** | Repository root |
| **Impact** | Misconfiguration risk (`CONTEXT`, `NEXT_PUBLIC_DISABLE_UPLOADS`) |

No `.env.example` file documenting required or optional environment variables.

**Remediation:** Add `.env.example` with descriptions for all env vars used in `utils.js` and blob pages.

---

#### M-03 — Markdown Rendering Without Sanitization Controls

| Field | Detail |
|-------|--------|
| **Severity** | Medium |
| **Component** | `components/markdown.jsx` |
| **Impact** | XSS if user-controlled markdown is ever introduced |

Currently all markdown content is developer-authored static strings. `markdown-to-jsx` renders without explicit `disableParsingRawHTML` or sanitization options.

**Remediation:** If user content is added, enable sanitization or switch to a hardened renderer.

---

#### M-04 — Server Action Logging of Full Payloads

| Field | Detail |
|-------|--------|
| **Severity** | Medium |
| **Component** | `app/blobs/actions.js:15` |
| **Impact** | Log noise; potential PII leakage if extended to real data |

`console.log('Stored shape with parameters:', parameters, ...)` runs on every upload in serverless logs.

**Remediation:** Remove or gate behind `NODE_ENV === 'development'`.

---

#### M-05 — Client-Callable Server Actions From Public Components

| Field | Detail |
|-------|--------|
| **Severity** | Medium |
| **Component** | `app/blobs/list.jsx`, `app/blobs/new-shape.jsx` |
| **Impact** | Easy enumeration/abuse of blob store via browser devtools |

Client components directly import and invoke `listShapesAction`, `getShapeAction`, `uploadShapeAction`.

**Remediation:** Route mutations through authenticated API routes with rate limiting.

---

#### M-06 — No Rate Limiting on Route Handlers or Server Actions

| Field | Detail |
|-------|--------|
| **Severity** | Medium |
| **Component** | `app/quotes/random/route.js`, all Server Actions |
| **Impact** | DoS via repeated invocations; blob store cost amplification |

**Remediation:** Netlify edge rate limiting or middleware-based throttling.

---

#### M-07 — README Version Drift

| Field | Detail |
|-------|--------|
| **Severity** | Medium (maintainability) |
| **Component** | `README.md` |
| **Impact** | Developer confusion; wrong setup expectations |

README states "Next.js 14" but `package.json` specifies Next.js 15.1.6.

**Remediation:** Update README to reflect Next.js 15 and current feature set.

---

### Low

#### L-01 — ESLint 8 (EOL) and Outdated Browserslist

Build emits: `Browserslist: caniuse-lite is outdated`. ESLint 8.57.1 is in maintenance mode.

**Remediation:** Upgrade to ESLint 9 with flat config; run `npx update-browserslist-db@latest`.

---

#### L-02 — No TypeScript

JavaScript-only codebase with no static type checking. Increases runtime error risk as complexity grows.

**Remediation:** Incremental TS migration starting with `actions.js` and `generator.js`.

---

#### L-03 — Email Field Uses `type="text"` in Feedback Form

`components/feedback-form.jsx` — email input lacks `type="email"` validation.

**Remediation:** Change to `type="email"`.

---

### Informational

| ID | Finding |
|----|---------|
| I-01 | No `.env.example` documenting required env vars (`CONTEXT`, `NEXT_PUBLIC_DISABLE_UPLOADS`) |
| I-02 | No observability (logging, tracing, error reporting) |
| I-03 | No authentication/authorization layer by design (demo) |
| I-04 | No database — blob store is the only mutable persistence |
| I-05 | Renovate configured via external Netlify template — depends on upstream config |
| I-06 | Static assets (`corgi.jpg`, `noise.png`) present and tracked in git |

---

## Dependency Audit Summary

```
Package          Current    Recommended   Direct  Critical CVEs
─────────────────────────────────────────────────────────────
next             15.1.6     ≥ 15.5.20     Yes     3 critical, 6+ high
react            18.3.1     18.3.1        Yes     —
react-dom        18.3.1     18.3.1        Yes     —
@netlify/blobs   ^8.1.0     latest        Yes     —
eslint           8.57.1     9.x           Dev     —
sharp            <0.35.0    ≥ 0.35.0      Trans   libvips CVEs (via next)
postcss          <8.5.10    ≥ 8.5.10      Trans   XSS in stringify (via next)
```

**Total npm audit:** 17 vulnerabilities (1 critical, 13 high, 3 moderate)

---

## Security Control Matrix

| Control | Status | Gap |
|---------|--------|-----|
| Authentication | ❌ Absent | Required for production |
| Authorization | ❌ Absent | Server Actions open |
| Input validation | ❌ Absent | Blobs, forms |
| CSRF protection | ⚠️ Partial | Next.js Server Action origin check only |
| Rate limiting | ❌ Absent | All endpoints |
| Security headers | ❌ Absent | CSP, HSTS, etc. |
| Secrets management | ⚠️ N/A | No secrets used |
| Dependency scanning | ❌ Absent | Manual only |
| SAST/DAST | ❌ Absent | — |
| Audit logging | ❌ Absent | console.log only |
| Encryption at rest | ✅ Netlify | Platform-managed |
| HTTPS | ✅ Netlify | Platform-managed |

---

## Build & Quality Verification

| Check | Result | Details |
|-------|--------|---------|
| `npm ci` | ✅ | 422 packages installed |
| `npm run lint` | ✅ | No warnings or errors |
| `npm run build` | ✅ | 11 static pages generated (Wikipedia fetch succeeded) |
| `npm audit` | ❌ | 17 vulnerabilities |
| Unit tests | ⬜ N/A | No test suite |
| E2E tests | ⬜ N/A | No test suite |

> **Note:** Build passed on 2026-07-07 through 2026-07-22 but failed on 2026-07-06 due to Wikipedia returning HTML during prerender. Treat build status as **flaky** until C-02 is remediated.

---

## Recommendations (Prioritized)

### Immediate (0–7 days)

1. **Upgrade Next.js to ≥ 15.5.20** — addresses critical RCE and auth bypass CVEs, plus transitive `sharp`/`postcss` fixes.
2. **Fix `/revalidation` prerender fragility** — add fetch error handling and dynamic rendering.
3. **Add CI pipeline** — lint + build + audit on every PR.

### Short-term (1–4 weeks)

4. **Add input validation** to blob Server Actions (schema + server-generated keys).
5. **Gate Server Actions** behind authentication or disable in production demo.
6. **Add security headers** via Netlify `_headers`.
7. **Update README** to Next.js 15.

### Medium-term (1–3 months)

8. **Introduce test suite** — unit tests for blob generator/actions; smoke e2e.
9. **Add observability** — structured logging, error tracking (Sentry/etc.).
10. **Consider TypeScript migration** for server-side code paths.

---

## Change Log vs. Prior Audit (2026-07-21)

| Item | Prior Status | Current Status |
|------|-------------|----------------|
| C-01 Next.js CVEs | Critical | **Unchanged** — still on 15.1.6 |
| C-02 Wikipedia prerender | Intermittent (passed 07-07 through 07-21) | **Unchanged** — passed again on 07-22; underlying fragility persists |
| H-01 Unauthenticated Server Actions | High | **Unchanged** |
| H-02 Blob sanitization | High | **Unchanged** |
| H-03 No CI/CD | High | **Unchanged** |
| H-04 No tests | High | **Unchanged** |
| H-05 Transitive vulns | 12 high | **Worsened** — 13 high (+1; `sharp` libvips CVEs surfaced) |
| M-07 Missing corgi.jpg | Resolved | **Still resolved** |
| Build status | ✅ Passing (14 consecutive days; flaky) | **✅ Passing** (15 consecutive days; still flaky) |
| main commit | 29734af | **Unchanged** |
| npm audit count | 16 vulns | **Worsened** — 17 vulns (+1) |

**No code changes** on `main` since the prior audit. All systemic risks remain open.

---

## Appendix: Files Reviewed

```
app/blobs/actions.js          app/blobs/editor.jsx         app/blobs/generator.js
app/blobs/list.jsx            app/blobs/new-shape.jsx      app/blobs/page.jsx
app/blobs/renderer.jsx        app/classics/page.jsx        app/edge/**
app/image-cdn/**              app/layout.jsx               app/page.jsx
app/quotes/random/route.js    app/revalidation/page.jsx    components/**
netlify/edge-functions/rewrite.js   netlify.toml           next.config.js
package.json                  package-lock.json            utils.js
public/__forms.html           renovate.json                README.md
```

---

*This report is generated automatically by the daily architecture audit cron. It reflects point-in-time analysis and should be reviewed by a human before acting on critical findings in production systems.*
