# Architecture Audit & Risk Report

**Repository:** HairAudit/next-platform-starter  
**Branch:** `cursor/architecture-audit-risk-report-28f1`  
**Audit date:** 2026-06-26  
**Auditor:** Automated architecture audit (Cursor Cloud Agent)

---

## Executive Summary

This repository is a **single-package Next.js 15 demo/starter application** deployed on **Netlify**. It showcases platform primitives (Edge Functions, Blobs, Image CDN, Forms, ISR) rather than implementing a production business domain. The codebase is small (~34 source files), well-scoped, and builds successfully.

**Overall risk posture: LOW–MODERATE** for its intended purpose as a platform starter template. Risk rises to **HIGH** if this template is deployed as-is for a production application with user-generated content, sensitive data, or compliance requirements.

| Category | Rating | Summary |
|----------|--------|---------|
| Security | **Moderate** | No auth, unauthenticated blob writes, unprotected cache invalidation, dependency CVEs |
| Reliability | **Low** | Minimal external dependencies; serverless auto-scaling |
| Maintainability | **Moderate** | No TypeScript, no tests, minimal CI |
| Scalability | **Low risk** | Fully serverless; no custom infra bottlenecks |
| Observability | **High gap** | No structured logging, metrics, or error tracking |
| Compliance / Data | **High gap** | No PII handling controls, data retention, or privacy policy hooks |

---

## System Architecture

### Topology

```mermaid
flowchart TB
    Browser[Browser / Client]
    CDN[Netlify CDN + Edge Network]
    EdgeFn["Edge Function<br/>/edge geo rewrite"]
    NextApp["Next.js 15 App Router<br/>(RSC + Client Components)"]
    RouteHandler["Route Handler<br/>GET /quotes/random"]
    ServerActions["Server Actions<br/>/blobs CRUD"]
    Blobs["Netlify Blob Store<br/>store: shapes"]
    StaticJSON["Static JSON<br/>data/quotes.json"]
    Wikipedia["Wikipedia REST API"]
    ImageCDN["Netlify Image CDN<br/>/.netlify/images"]
    Forms["Netlify Forms<br/>/__forms.html"]

    Browser --> CDN
    CDN --> EdgeFn
    EdgeFn --> NextApp
    NextApp --> RouteHandler
    NextApp --> ServerActions
    ServerActions --> Blobs
    RouteHandler --> StaticJSON
    NextApp --> Wikipedia
    NextApp --> ImageCDN
    Browser --> Forms
```

### Component Inventory

| Layer | Technology | Notes |
|-------|------------|-------|
| Frontend | Next.js 15.1.6, React 18.3, Tailwind 3.4, daisyUI 4.12 | App Router, mix of RSC and client components |
| API | Next.js Route Handlers + Server Actions | Deployed as Netlify Serverless Functions |
| Edge | Netlify Edge Function (`netlify/edge-functions/rewrite.js`) | Geo-based URL rewrite at `/edge` |
| Storage | Netlify Blobs (`shapes` store) | Only mutable persistence layer |
| Static data | `data/quotes.json` | Bundled at build time |
| Hosting | Netlify (Next Runtime v5) | `netlify.toml` — build only, no advanced config |
| External APIs | Wikipedia REST API | Used on `/revalidation` page |

### Entry Points

| Type | Path / Action | Auth | Data mutation |
|------|---------------|------|---------------|
| Page (static) | `/`, `/classics`, `/image-cdn`, `/edge/*` | None | No |
| Page (dynamic) | `/revalidation` | None | Yes — cache tag invalidation |
| Page (interactive) | `/blobs` | None | Yes — blob upload/list/read |
| Route Handler | `GET /quotes/random` | None | No |
| Server Actions | `uploadShapeAction`, `listShapesAction`, `getShapeAction` | None | Yes |
| Edge Function | `GET /edge` → rewrite | None | No |
| Netlify Forms | `POST /__forms.html` | None (spam risk) | Yes — form submissions |

---

## Risk Register

Severity uses: **Critical / High / Medium / Low / Informational**

### R-001 — Unauthenticated Server Actions & Blob Storage Writes

| Field | Value |
|-------|-------|
| **Severity** | **High** (if deployed beyond demo) / **Medium** (as starter) |
| **Category** | Security — Authorization |
| **Location** | `app/blobs/actions.js` |
| **Status** | Open |

**Description:** Blob upload, list, and read operations are exposed via Next.js Server Actions with no authentication or authorization. Any anonymous visitor can write arbitrary JSON to the `shapes` blob store (unless `NEXT_PUBLIC_DISABLE_UPLOADS=true`).

**Evidence:**
```9:16:app/blobs/actions.js
// Always be sanitizing data in real sites!
export async function uploadShapeAction({ parameters }) {
    if (uploadDisabled) throw new Error('Sorry, uploads are disabled');

    const key = parameters.name;
    await store().setJSON(key, parameters);
    console.log('Stored shape with parameters:', parameters, 'to key:', key);
}
```

**Impact:** Storage abuse, cost inflation, data pollution, potential overwrite of existing keys if names collide.

**Recommendations:**
1. Add authentication (Netlify Identity, Auth0, Clerk, etc.) before any write operation.
2. Validate and sanitize all `parameters` fields; enforce schema with size limits.
3. Use server-side-only env flags (not `NEXT_PUBLIC_*`) for upload toggles.
4. Implement rate limiting per IP/session on upload actions.

---

### R-002 — No Input Validation or Sanitization on Blob Data

| Field | Value |
|-------|-------|
| **Severity** | **High** |
| **Category** | Security — Input validation |
| **Location** | `app/blobs/actions.js`, `app/blobs/list.jsx` |
| **Status** | Open (acknowledged in code comments) |

**Description:** User-supplied blob parameters are stored and later rendered without validation. Keys are taken directly from client input (`parameters.name`). Stored JSON is displayed via `JSON.stringify` and SVG paths are rendered from stored data.

**Impact:** Stored XSS if malicious SVG/path data is injected; key enumeration; blob store pollution.

**Recommendations:**
1. Validate blob parameters against a strict schema (Zod/Yup).
2. Sanitize SVG path data before rendering in `ShapeRenderer`.
3. Generate keys server-side; do not trust client-provided names.
4. Add content-type and size limits on blob payloads.

---

### R-003 — Unprotected On-Demand Cache Revalidation

| Field | Value |
|-------|-------|
| **Severity** | **Medium** |
| **Category** | Security — Availability / DoS |
| **Location** | `app/revalidation/page.jsx` |
| **Status** | Open |

**Description:** The revalidation form exposes a public Server Action that calls `revalidateTag('randomWiki')` with no authentication, CSRF protection, or rate limiting.

**Evidence:**
```40:44:app/revalidation/page.jsx
    async function revalidateWiki() {
        'use server';
        revalidateTag(tagName);
    }
```

**Impact:** Attackers can trigger repeated cache invalidations, increasing origin fetches to Wikipedia and rebuild costs.

**Recommendations:**
1. Protect revalidation behind auth or a signed webhook secret.
2. Rate-limit revalidation endpoints.
3. In production, restrict revalidation to CMS webhooks with HMAC verification.

---

### R-004 — Dependency Vulnerabilities (npm audit)

| Field | Value |
|-------|-------|
| **Severity** | **Critical** (Next.js aggregate) / **High** (transitive dev deps) |
| **Category** | Security — Supply chain |
| **Location** | `package.json`, `package-lock.json` |
| **Status** | Open |

**Description:** `npm audit` reports **16 vulnerabilities** (1 critical, 10 high, 5 moderate) as of audit date.

**Notable advisories affecting `next@15.1.6`:**
- GHSA-3h52-269p-cp9r — Information exposure in dev server (origin verification)
- GHSA-67rr-84xm-4c7r — DoS via cache poisoning
- GHSA-g5qg-72qw-gw5v — Cache key confusion (Image Optimization API)
- GHSA-xv57-4mr9-wg8v — Content injection (Image Optimization)
- GHSA-4342-x723-ch2f — SSRF via middleware redirect handling

Additional transitive issues in ESLint/PostCSS/yaml/minimatch chains.

**Impact:** Varies by advisory; production Netlify deployment mitigates some dev-server-only issues, but Image Optimization and cache-related CVEs may still apply.

**Recommendations:**
1. Upgrade `next` to latest patched 15.x (audit suggests ≥15.5.19).
2. Run `npm audit fix` and review remaining items.
3. Enable Dependabot or ensure Renovate config is active on the fork.
4. Add CI step: `npm audit --audit-level=high` (fail on critical/high).

---

### R-005 — No Authentication or Authorization Layer

| Field | Value |
|-------|-------|
| **Severity** | **Medium** (template) / **Critical** (production fork) |
| **Category** | Security — Identity |
| **Location** | Entire application |
| **Status** | Open by design |

**Description:** No middleware, session management, RBAC, or API key validation exists. No `middleware.js` file is present.

**Impact:** All server-side mutations and data reads are publicly accessible.

**Recommendations:**
1. Add Next.js middleware for protected routes if extending beyond demo.
2. Document that auth is intentionally absent in the starter.
3. For HairAudit production use, define auth requirements before feature development.

---

### R-006 — Client-Exposed Upload Disable Flag

| Field | Value |
|-------|-------|
| **Severity** | **Medium** |
| **Category** | Security — Configuration |
| **Location** | `utils.js` |
| **Status** | Open |

**Description:** Upload disabling uses `NEXT_PUBLIC_DISABLE_UPLOADS`, which is embedded in the client bundle and only checked server-side in the action. The UI disables the button client-side, but the flag name exposes intent.

**Evidence:**
```37:37:utils.js
export const uploadDisabled = process.env.NEXT_PUBLIC_DISABLE_UPLOADS?.toLowerCase() === "true";
```

**Recommendations:**
1. Use a server-only env var (e.g., `DISABLE_BLOB_UPLOADS`) without `NEXT_PUBLIC_` prefix.
2. Enforce exclusively in Server Actions; treat client UI disable as UX only.

---

### R-007 — No Automated Test Suite

| Field | Value |
|-------|-------|
| **Severity** | **Medium** |
| **Category** | Maintainability / Quality |
| **Location** | Repository-wide |
| **Status** | Open |

**Description:** No unit, integration, or E2E tests. No test runner configured in `package.json`.

**Impact:** Regressions in Server Actions, edge routing, and API routes will not be caught before deploy.

**Recommendations:**
1. Add Vitest/Jest for utils and server action logic.
2. Add Playwright for critical user flows (/blobs upload, /quotes/random).
3. Gate merges on test pass in CI.

---

### R-008 — No CI/CD Pipeline Beyond Netlify Build

| Field | Value |
|-------|-------|
| **Severity** | **Medium** |
| **Category** | Operational |
| **Location** | `.github/` (absent), `netlify.toml` |
| **Status** | Open |

**Description:** No GitHub Actions, GitLab CI, or pre-deploy quality gates. Netlify runs `npm run build` on deploy only. Renovate config extends a shared template but automated dependency PRs depend on repo setup.

**Impact:** Broken builds, lint failures, and security regressions can reach production.

**Recommendations:**
1. Add CI workflow: install → lint → build → audit.
2. Require PR checks before merge to `main`.
3. Configure Netlify deploy previews for PRs.

---

### R-009 — No Observability Stack

| Field | Value |
|-------|-------|
| **Severity** | **Medium** |
| **Category** | Operational |
| **Location** | `app/blobs/actions.js`, `app/blobs/list.jsx` |
| **Status** | Open |

**Description:** Logging is limited to `console.log` in server actions and client effects. No error tracking (Sentry, etc.), APM, or structured logging.

**Impact:** Production incidents will be difficult to diagnose; no alerting on failures or abuse.

**Recommendations:**
1. Integrate error tracking (Sentry, Datadog, etc.).
2. Replace `console.log` with structured server-side logging.
3. Monitor Netlify function duration, error rates, and blob store usage.

---

### R-010 — JavaScript-Only Codebase (No TypeScript)

| Field | Value |
|-------|-------|
| **Severity** | **Low–Medium** |
| **Category** | Maintainability |
| **Location** | All source files |
| **Status** | Open |

**Description:** Entire codebase is plain JavaScript/JSX. Server Action inputs, blob schemas, and API responses are untyped.

**Impact:** Runtime type errors, harder refactoring, weaker IDE support as codebase grows.

**Recommendations:**
1. Migrate incrementally to TypeScript (`tsconfig.json`, rename key files).
2. At minimum, add JSDoc types on Server Actions and shared utils.

---

### R-011 — External API Dependency Without Resilience Patterns

| Field | Value |
|-------|-------|
| **Severity** | **Low** |
| **Category** | Reliability |
| **Location** | `app/revalidation/page.jsx` |
| **Status** | Open |

**Description:** Wikipedia API fetch has no timeout, retry, or error boundary. Failures will propagate to page render.

**Impact:** `/revalidation` page errors if Wikipedia is unreachable or returns unexpected payloads.

**Recommendations:**
1. Add fetch timeout and try/catch with fallback UI.
2. Validate response shape before accessing `extract`, `title`, etc.

---

### R-012 — Netlify Forms Spam / Abuse Surface

| Field | Value |
|-------|-------|
| **Severity** | **Low–Medium** |
| **Category** | Security — Abuse |
| **Location** | `components/feedback-form.jsx`, `public/__forms.html` |
| **Status** | Open |

**Description:** Public feedback form with no CAPTCHA, honeypot, or rate limiting.

**Impact:** Spam submissions, potential harassment via form content.

**Recommendations:**
1. Enable Netlify Forms spam filtering.
2. Add honeypot field and/or CAPTCHA for production deployments.

---

### R-013 — Minimal Security Headers & CSP Configuration

| Field | Value |
|-------|-------|
| **Severity** | **Medium** |
| **Category** | Security — Headers |
| **Location** | `next.config.js`, `netlify.toml` |
| **Status** | Open |

**Description:** No Content-Security-Policy, HSTS, X-Frame-Options, or other security headers configured in Next.js or Netlify config.

**Impact:** Increased XSS impact, clickjacking risk, no defense-in-depth.

**Recommendations:**
1. Add security headers in `next.config.js` `headers()` or `netlify.toml` `[[headers]]`.
2. Define CSP appropriate for Tailwind/daisyUI and external links (Wikipedia, Unsplash).

---

### R-014 — README Version Drift

| Field | Value |
|-------|-------|
| **Severity** | **Informational** |
| **Category** | Documentation |
| **Location** | `README.md` |
| **Status** | Open |

**Description:** README references Next.js 14; `package.json` specifies Next.js 15.1.6.

**Recommendations:** Update README to reflect current stack versions.

---

## Architecture Strengths

1. **Clear separation of concerns** — Feature demos colocated under `app/` with shared components in `components/`.
2. **Platform-native patterns** — Correct use of Netlify Edge Functions, Blobs, and Image CDN without over-engineering.
3. **Server Actions for mutations** — Modern Next.js pattern; easy to extend with auth middleware later.
4. **Build health** — `npm run lint` passes; `npm run build` succeeds with expected static/dynamic route split.
5. **Dependency automation** — Renovate config extends Netlify template standards.
6. **Minimal attack surface** — Small codebase, no database credentials, no secrets in repo.

---

## Data Flow Summary

### Blob Upload Flow (highest risk path)

```
Client (NewShape) → uploadShapeAction({ parameters })
  → getStore('shapes').setJSON(key, parameters)
  → Netlify Blob Store (strong consistency)
  → listShapesAction / getShapeAction (unauthenticated read)
  → ShapeRenderer (SVG from stored params)
```

### Cache Revalidation Flow

```
Client form POST → revalidateWiki() Server Action
  → revalidateTag('randomWiki')
  → Next fetch cache invalidated
  → Next request triggers background rebuild + Wikipedia fetch
```

---

## Prioritized Remediation Roadmap

### P0 — Immediate (before any production use)

| # | Action | Addresses |
|---|--------|-----------|
| 1 | Upgrade Next.js to latest patched 15.x | R-004 |
| 2 | Add authentication to all Server Actions that mutate state | R-001, R-005 |
| 3 | Implement input validation/sanitization on blob operations | R-002 |
| 4 | Protect cache revalidation with secret or auth | R-003 |

### P1 — Short term

| # | Action | Addresses |
|---|--------|-----------|
| 5 | Add CI pipeline (lint, build, audit) | R-008 |
| 6 | Add security headers (CSP, HSTS) | R-013 |
| 7 | Replace `NEXT_PUBLIC_DISABLE_UPLOADS` with server-only flag | R-006 |
| 8 | Add error tracking and structured logging | R-009 |

### P2 — Medium term

| # | Action | Addresses |
|---|--------|-----------|
| 9 | Introduce TypeScript | R-010 |
| 10 | Add unit + E2E tests | R-007 |
| 11 | Harden external API calls (timeout, fallback) | R-011 |
| 12 | Form spam protection | R-012 |

---

## Audit Methodology

This report was produced by:

1. **Repository structure analysis** — directory layout, dependency graph, deployment config
2. **Static code review** — all 34 JS/JSX source files, config files, and edge functions
3. **Dependency scan** — `npm audit` on installed lockfile
4. **Build verification** — `npm run lint` and `npm run build` after `npm install`
5. **Architecture mapping** — entry points, data flows, external integrations

**Out of scope:** Penetration testing, runtime Netlify configuration review, production environment variable audit, and load testing.

---

## Appendix: File Manifest

| Path | Role |
|------|------|
| `app/layout.jsx` | Root layout, metadata |
| `app/page.jsx` | Home — context demo + random quote |
| `app/blobs/*` | Blob CRUD demo (highest risk area) |
| `app/revalidation/page.jsx` | ISR + on-demand revalidation demo |
| `app/quotes/random/route.js` | Public JSON API |
| `app/classics/page.jsx` | Netlify Forms demo |
| `app/image-cdn/page.jsx` | Image CDN demo |
| `app/edge/*` | Edge routing demo pages |
| `netlify/edge-functions/rewrite.js` | Geo-based rewrite |
| `netlify.toml` | Build configuration |
| `utils.js` | Shared utilities, env helpers |
| `components/*` | UI components (markdown, forms, alerts) |

---

*Report generated automatically. Re-run audit after significant architectural changes or before production deployment.*
