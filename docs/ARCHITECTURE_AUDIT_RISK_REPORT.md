# Architecture Audit & Risk Report

**Repository:** `next-platform-starter` (HairAudit/next-platform-starter)  
**Audit date:** 2026-06-24  
**Branch audited:** `main`  
**Auditor:** Cursor Cloud Agent (automated architecture audit)

---

## Executive Summary

This repository is a **single-app Next.js 15 Netlify Platform Starter** — a public demo/educational site showcasing Netlify primitives (Blobs, Edge Functions, Image CDN, Forms, ISR). It is **not** a production SaaS backend.

| Metric | Value |
|--------|-------|
| Application files | ~30 source files |
| Tech stack | Next.js 15.1.6, React 18.3, Tailwind/daisyUI, Netlify |
| Database | None (static JSON + Netlify Blobs) |
| Authentication | None |
| Test coverage | 0% (no tests) |
| CI/CD in repo | None (Netlify build only) |

### Risk Posture Overview

| Severity | Count | Primary themes |
|----------|-------|----------------|
| **Critical** | 2 | Unauthenticated blob writes, unauthenticated cache invalidation |
| **High** | 6 | No auth layer, no input validation, no tests, no observability, Wikipedia SPOF, no error boundaries |
| **Medium** | 10 | Rate limiting, security headers, error handling gaps, markdown XSS latent risk |
| **Low** | 8 | Documentation drift, logging, timeouts, env documentation |
| **Informational** | 6 | Expected demo limitations (no DB, no cron, no retry) |

**Overall assessment:** Acceptable for a **public demo template** with no sensitive data. **Not production-ready** without significant hardening if extended into a real product.

---

## System Architecture

### Logical Topology

```mermaid
flowchart TB
    subgraph Client["Browser"]
        Pages["Next.js Pages<br/>(RSC + Client Components)"]
    end

    subgraph Netlify["Netlify Platform"]
        Edge["Edge Function<br/>geo rewrite /edge"]
        NextRuntime["Next.js Runtime v5"]
        Blobs[("Netlify Blobs<br/>store: shapes")]
        ImageCDN["Image CDN"]
        Forms["Netlify Forms"]
        Fn["Serverless Functions<br/>Route Handlers + Server Actions"]
    end

    subgraph Static["In-Repo Data"]
        Quotes["data/quotes.json"]
        Public["public/ assets"]
    end

    subgraph External["External APIs"]
        Wiki["Wikipedia REST API"]
    end

    Pages --> Edge
    Edge --> Pages
    Pages --> NextRuntime
    NextRuntime --> Fn
    Fn --> Blobs
    Fn --> Quotes
    Fn --> Wiki
    Pages --> ImageCDN
    Pages --> Forms
    Pages --> Public
```

### Entry Points

| Surface | Path | Auth | Mutations |
|---------|------|------|-----------|
| Pages (RSC) | `app/**/page.jsx` | None | Read-only |
| API route | `GET /quotes/random` | None | Read-only |
| Server actions | `app/blobs/actions.js` | None | **Write** (blob CRUD) |
| Server action | `app/revalidation/page.jsx` | None | **Write** (cache invalidation) |
| Netlify Forms | `POST /__forms.html` | None | Write (external) |
| Edge function | `/edge` geo rewrite | None | Read-only |

### Dependencies

| Dependency | Type | Failure impact |
|------------|------|----------------|
| Netlify platform | Hosting/runtime | Full outage |
| Netlify Blobs | Object storage | Blob features fail |
| Wikipedia REST API | External HTTP | Revalidation page crashes |
| Netlify Forms | Platform service | Feedback form fails |
| Netlify Image CDN | Platform service | Degraded images in dev only |

### Environment Variables

| Variable | Scope | Purpose |
|----------|-------|---------|
| `CONTEXT` | Server | Netlify build/runtime context |
| `NEXT_PUBLIC_DISABLE_UPLOADS` | Public | Feature flag to disable blob uploads |

No `.env.example` file exists. No secrets are referenced in source code.

---

## Risk Register

### Critical Risks

#### C-01: Unauthenticated Blob Store Mutations

| Field | Detail |
|-------|--------|
| **Severity** | Critical |
| **Likelihood** | High (if deployed publicly with uploads enabled) |
| **Impact** | Storage abuse, data overwrite, cost amplification, data enumeration |
| **Location** | `app/blobs/actions.js` |

Anyone who can reach the deployed site can upload, list, and read objects in the Netlify Blob store. There is no authentication, ownership model, key namespace isolation, size limits, or rate limiting.

```10:26:app/blobs/actions.js
export async function uploadShapeAction({ parameters }) {
    if (uploadDisabled) throw new Error('Sorry, uploads are disabled');

    const key = parameters.name;
    await store().setJSON(key, parameters);
    console.log('Stored shape with parameters:', parameters, 'to key:', key);
}

export async function listShapesAction() {
    const data = await store().list();
    const keys = data.blobs.map(({ key }) => key);
    return keys;
}

export async function getShapeAction({ keyName }) {
    const data = await store().get(keyName, { type: 'json' });
    return data;
}
```

The codebase explicitly acknowledges missing sanitization (line 9). Server actions can be invoked directly, bypassing the UI.

**Remediation:** Add authentication/authorization, per-user key prefixes, Zod schema validation, blob size limits, rate limiting, and quota enforcement.

---

#### C-02: Unauthenticated Cache Invalidation

| Field | Detail |
|-------|--------|
| **Severity** | Critical |
| **Likelihood** | Medium |
| **Impact** | Cache thrashing, DoS via repeated revalidation, upstream API hammering |
| **Location** | `app/revalidation/page.jsx` |

Any visitor can trigger `revalidateTag('randomWiki')` via a public form with no secret or role check.

```41:44:app/revalidation/page.jsx
    async function revalidateWiki() {
        'use server';
        revalidateTag(tagName);
    }
```

**Remediation:** Protect with authentication, a shared secret header, or move to a signed webhook endpoint.

---

### High Risks

#### H-01: No Authentication or Authorization Layer

| Field | Detail |
|-------|--------|
| **Severity** | High |
| **Location** | Entire application |

No `middleware.js`, no auth library (Clerk, NextAuth, Auth0, Supabase Auth), no session/JWT validation, no protected routes. All pages, API routes, and server actions are publicly accessible.

---

#### H-02: No Input Validation on Server Actions

| Field | Detail |
|-------|--------|
| **Severity** | High |
| **Location** | `app/blobs/actions.js`, `app/blobs/new-shape.jsx` |

No Zod, Yup, or custom validation. `uploadShapeAction` trusts the full `parameters` object from the client, including `name` (used as blob key). Client-side generation is not a security boundary.

---

#### H-03: Zero Test Coverage

| Field | Detail |
|-------|--------|
| **Severity** | High |
| **Location** | Entire repository |

No test files, no test runner in `package.json`, no CI test gate. Only `lint` script exists. Regression risk is unmitigated for any future changes.

---

#### H-04: No Observability or Error Tracking

| Field | Detail |
|-------|--------|
| **Severity** | High |
| **Location** | Entire repository |

No Sentry, OpenTelemetry, structured logging, health check endpoint, or metrics. Only 3 `console.log` call sites. Production incidents would be invisible.

---

#### H-05: Unhandled External API Failures (Wikipedia)

| Field | Detail |
|-------|--------|
| **Severity** | High |
| **Location** | `app/revalidation/page.jsx` |

Server-side Wikipedia `fetch` has no try/catch, no HTTP status check, and no fallback content. API failure crashes the page render.

```58:63:app/revalidation/page.jsx
async function RandomWikiArticle() {
    const randomWiki = await fetch(randomWikiUrl, {
        next: { revalidate: revalidateTTL, tags: [tagName] }
    });

    const content = await randomWiki.json();
```

---

#### H-06: No Error Boundaries

| Field | Detail |
|-------|--------|
| **Severity** | High |
| **Location** | Missing `app/error.js`, `app/global-error.js` |

Unhandled server or client errors propagate to the default Next.js error page with no graceful degradation or recovery UX.

---

### Medium Risks

#### M-01: No Rate Limiting

No rate limiting on blob upload server actions, `/quotes/random` route handler, or cache revalidation. Open to abuse if deployed publicly.

#### M-02: No Security Headers

`next.config.js` contains only `reactStrictMode`. `netlify.toml` has no `[[headers]]` block. Missing: CSP, HSTS, X-Frame-Options, X-Content-Type-Options, Referrer-Policy.

#### M-03: Stored Blob Data Rendered Without Schema Enforcement

Blob JSON flows into SVG rendering (`app/blobs/renderer.jsx`). React mitigates HTML XSS, but `colors` from stored data are injected into SVG `stopColor` without validation.

#### M-04: Markdown Renderer Allows Raw HTML (Latent XSS)

`markdown-to-jsx` renders raw HTML by default (`components/markdown.jsx`). Currently safe because content is developer-authored static strings. Becomes an XSS vector if user-controlled content is ever passed.

#### M-05: Client-Side Error Handling Gaps

`RandomQuote` catches errors but only logs them; UI stays on "Loading..." forever (`components/random-quote.jsx`). Blob upload failures are silent on the client.

#### M-06: No Fetch Timeouts

All `fetch` calls use platform default timeouts. No `AbortSignal` or explicit timeout wrappers. Slow upstream APIs can hang requests.

#### M-07: Blob Key Collision / Overwrite

Upload key derived from user-generated `parameters.name`. Collision results in silent overwrite with no versioning.

#### M-08: No CI/CD Pipeline in Repository

No `.github/workflows`, no `.gitlab-ci.yml`. Build/deploy relies entirely on Netlify platform configuration with no automated lint/build/test gate in version control.

#### M-09: Feedback Form Weak Validation

Email field uses `type="text"` (no format validation). No server-side validation in app code — delegated entirely to Netlify Forms. Spam/abuse risk.

#### M-10: Production Logging of User Payloads

`console.log('Stored shape with parameters:', parameters)` in server action may retain user data in production logs.

---

### Low Risks

#### L-01: Documentation Drift

README references Next.js 14; `package.json` specifies Next.js 15.1.6.

#### L-02: No `.env.example`

Environment variables are undocumented except in source code comments.

#### L-03: No Idempotency on Blob Uploads

Single `setJSON` with no idempotency keys. Last-write-wins semantics.

#### L-04: Client Upload Gate Is Feature Flag, Not Access Control

`NEXT_PUBLIC_DISABLE_UPLOADS` is visible in client bundle. Server re-checks the flag, but when uploads are enabled there is still no auth.

#### L-05: Error Messages Exposed to Client

Feedback form exposes HTTP status and raw exception strings to users (`components/feedback-form.jsx`).

#### L-06: Static Quotes Require Redeploy to Update

`data/quotes.json` is bundled at build time with no runtime update mechanism.

#### L-07: No Multi-Region / Failover Configuration

Relies entirely on Netlify platform HA with no application-level redundancy.

#### L-08: ESLint-Only Quality Gate

`next lint` with `next/core-web-vitals` only. No TypeScript, no Prettier in CI, no security scanning.

---

### Informational (Expected for Demo Scope)

| ID | Finding | Notes |
|----|---------|-------|
| I-01 | No database / SQL layer | No SQL injection surface |
| I-02 | No Supabase / RLS | N/A |
| I-03 | No webhook integrations | No Stripe signature verification needed |
| I-04 | No background jobs / cron | N/A for demo |
| I-05 | No retry / circuit breaker logic | Acceptable for demo |
| I-06 | No CORS configuration | Single-origin GET API only |

---

## Positive Findings

1. **No committed secrets** — `.env*` gitignored, no hardcoded API keys or credentials
2. **No dangerous DOM patterns** — no `dangerouslySetInnerHTML`, `eval()`, or `innerHTML`
3. **React default escaping** for most rendered text (quotes, Wikipedia extract)
4. **External links** use `rel="noopener noreferrer"` with `target="_blank"`
5. **`uploadDisabled` re-checked server-side** in blob upload action
6. **Next.js Server Actions** include framework-level CSRF/origin checks
7. **Blob store uses `consistency: 'strong'`** for read-after-write consistency
8. **ISR with tag-based revalidation** is a sound caching pattern for the demo
9. **Renovate configured** for automated dependency updates
10. **Edge function** uses only Netlify-provided geo context (no user input in path)

---

## Security Boundary Diagram

```mermaid
flowchart TB
    subgraph PublicInternet["Public Internet"]
        User["Anonymous User"]
    end

    subgraph NextApp["Next.js App — No Middleware"]
        Pages["All Pages — Public"]
        API["GET /quotes/random"]
        SA_Blobs["Server Actions: upload/list/get blobs"]
        SA_Reval["Server Action: revalidateTag"]
        Forms["Netlify Forms POST"]
    end

    subgraph External["External Services"]
        Blobs[("Netlify Blob Store")]
        Wiki["Wikipedia API"]
        NetlifyForms["Netlify Forms Backend"]
    end

    User --> Pages
    User --> API
    User -->|"No auth, no validation"| SA_Blobs
    User -->|"No auth, no secret"| SA_Reval
    User --> Forms

    SA_Blobs --> Blobs
    SA_Reval --> Wiki
    Pages --> Wiki
    Forms --> NetlifyForms
```

---

## Remediation Roadmap

### P0 — Before Any Production Use

| # | Action | Addresses |
|---|--------|-----------|
| 1 | Add authentication and authorization to all mutating server actions | C-01, C-02, H-01 |
| 2 | Add input validation (Zod schemas) for blob payloads and form data | H-02, M-03 |
| 3 | Add blob size limits, key pattern validation, and per-user namespaces | C-01 |
| 4 | Protect cache revalidation with auth or shared secret | C-02 |

### P1 — Production Hardening

| # | Action | Addresses |
|---|--------|-----------|
| 5 | Add rate limiting (edge middleware or Netlify Functions) | M-01 |
| 6 | Configure security headers (CSP, HSTS, etc.) | M-02 |
| 7 | Add error boundaries (`error.js`, `global-error.js`) | H-06 |
| 8 | Add try/catch with fallback for external API calls | H-05, M-05 |
| 9 | Add observability (Sentry or equivalent) | H-04 |
| 10 | Add CI pipeline with lint + build + test gates | M-08 |

### P2 — Quality & Maintainability

| # | Action | Addresses |
|---|--------|-----------|
| 11 | Add test suite (route handlers, server actions, components) | H-03 |
| 12 | Harden Markdown component (disable raw HTML or sanitize) | M-04 |
| 13 | Add fetch timeouts with `AbortSignal` | M-06 |
| 14 | Remove/redact `console.log` of user payloads in production | M-10 |
| 15 | Create `.env.example` with documented variables | L-02 |
| 16 | Update README to reflect Next.js 15 | L-01 |

### P3 — Future Enhancements (If Productizing)

| # | Action |
|---|--------|
| 17 | Migrate to TypeScript for type safety |
| 18 | Add health check endpoint (`/api/health`) |
| 19 | Add structured logging with correlation IDs |
| 20 | Evaluate database layer if persistent relational data is needed |
| 21 | Add webhook signature verification for any payment/CMS integrations |

---

## Appendix: File Inventory

### Application Code

| Directory | Files | Purpose |
|-----------|-------|---------|
| `app/` | 18 | Routes, layouts, server actions, API handler |
| `components/` | 11 | Shared UI components |
| `data/` | 1 | Static quote dataset |
| `netlify/edge-functions/` | 1 | Geo-based URL rewrite |
| `public/` | 6 | Static assets, Netlify Forms stub |
| `styles/` | 1 | Global CSS |

### Configuration

| File | Purpose |
|------|---------|
| `package.json` | Dependencies and scripts |
| `next.config.js` | Next.js configuration |
| `netlify.toml` | Netlify build configuration |
| `tailwind.config.js` | Tailwind CSS configuration |
| `renovate.json` | Dependency automation |
| `.eslintrc.json` | ESLint rules |
| `jsconfig.json` | Path aliases |

### Absent (Notable Gaps)

- `middleware.js` / `middleware.ts`
- `error.js` / `global-error.js`
- `loading.js` suspense boundaries
- `.env.example`
- Test files (`*.test.*`, `*.spec.*`)
- CI/CD workflow files
- Architecture decision records (ADRs)
- Database schema / migrations
- Docker / Terraform / IaC

---

*This report was generated by automated codebase analysis. Findings should be reviewed by a human architect before acting on remediation items.*
