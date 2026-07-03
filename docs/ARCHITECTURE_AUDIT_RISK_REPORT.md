# Architecture Audit & Risk Report

**Project:** next-netlify-platform-starter  
**Repository:** HairAudit/next-platform-starter  
**Audit date:** 2026-07-03  
**Auditor:** Cursor Automation (scheduled cron)  
**Branch audited:** `main` @ `29734af`  
**Report version:** 2026-07-03

---

## Executive Summary

This repository is a **Netlify + Next.js 15 demo/starter template** (~1,771 LOC across 30 source files). It showcases Netlify Core Primitives (Blobs, Edge Functions, Image CDN, Forms, on-demand revalidation) and is **not a production SaaS application**. There is no authentication layer, no database, no test suite, and no CI/CD pipeline.

The application **builds and lints cleanly** on the current commit. However, **16 npm audit vulnerabilities** remain (1 critical in `next@15.1.6` spanning 23 advisory paths), and several **intentionally unprotected Server Actions** would become high-severity risks if this template were deployed as-is for user-generated content or business logic.

| Severity | Count | Status vs. prior audit (2026-07-02) |
|----------|-------|-------------------------------------|
| Critical | 1     | Unchanged                           |
| High     | 4     | Unchanged                           |
| Medium   | 7     | +1 (missing demo asset)             |
| Low      | 3     | Unchanged                           |
| Info     | 5     | Unchanged                           |

**Overall risk posture:** **Moderate for a public demo; High if reused without hardening for production.**

### Changes Since Last Audit (2026-07-02)

- **No code changes** on `main` since the prior audit (`29734af` unchanged).
- **Re-verification performed:** `npm ci`, `npm run build`, `npm run lint`, and `npm audit` all re-run on 2026-07-03; core findings are stable.
- **New finding (M-07):** `public/images/corgi.jpg` is referenced by the Image CDN demo but is absent from the repository — broken image on `/image-cdn`.
- **Upstream divergence noted:** The Netlify template (`netlify-templates/next-platform-starter`) has advanced to Next.js 16 / React 19; this fork remains on Next.js 15.1.6 / React 18.3.1.
- **npm audit fix target unchanged:** recommended Next.js upgrade remains `15.5.20` (latest published: `16.2.10`).

---

## Architecture Overview

```mermaid
flowchart TB
    subgraph Client
        Browser[Browser / React Client Components]
    end

    subgraph Netlify
        CDN[Netlify CDN + Image CDN]
        EF[Edge Function: /edge geo rewrite]
        SF[Serverless Functions]
        Blobs[(Netlify Blob Store: shapes)]
        Forms[Netlify Forms]
    end

    subgraph NextApp[Next.js 15 App Router]
        Pages[Static & Server Pages]
        SA[Server Actions]
        RH[Route Handler: /quotes/random]
    end

    subgraph External
        Wiki[Wikipedia REST API]
    end

    Browser --> CDN
    Browser --> Pages
    Browser --> SA
    Browser --> RH
    EF --> Pages
    SA --> SF
    SF --> Blobs
    Pages --> Wiki
    Browser --> Forms
    CDN --> Pages
```

### Technology Stack

| Layer | Technology | Version |
|-------|-----------|---------|
| Framework | Next.js (App Router) | 15.1.6 |
| UI | React | 18.3.1 |
| Styling | Tailwind CSS + daisyUI | 3.4.x / 4.12.x |
| Hosting | Netlify (Next Runtime v5) | — |
| Storage | @netlify/blobs | ^8.1.0 |
| Dependency automation | Renovate | netlify-templates config |

### Route Map

| Route | Rendering | Purpose |
|-------|-----------|---------|
| `/` | Static (SSG) | Landing, runtime context card, client-fetched quote |
| `/blobs` | Static + Server Actions | Blob upload/list demo |
| `/revalidation` | Server + Server Action | On-demand cache tag invalidation |
| `/quotes/random` | Dynamic (force-dynamic) | JSON quote API |
| `/edge` | Edge rewrite → AU/non-AU pages | Geo-based routing demo |
| `/image-cdn` | Static | next/image + Netlify Image CDN |
| `/classics` | Static | Netlify Forms feedback demo |

### Data Flow Highlights

1. **Blob mutations:** Client → `uploadShapeAction` → Netlify Blobs (`shapes` store, strong consistency).
2. **Cache invalidation:** Form POST → inline `revalidateWiki` Server Action → `revalidateTag('randomWiki')`.
3. **Edge routing:** Request to `/edge` → `netlify/edge-functions/rewrite.js` → rewrite based on `context.geo.country.code`.
4. **Forms:** Client `fetch` POST → `public/__forms.html` → Netlify Forms backend.

---

## Verification Results

| Check | Result | Notes |
|-------|--------|-------|
| `npm ci` | ✅ Pass | Clean install (2026-07-03) |
| `npm run build` | ✅ Pass | 11 routes compiled; 1 dynamic handler |
| `npm run lint` | ✅ Pass | No ESLint warnings or errors |
| `npm audit` | ❌ 16 vulnerabilities | 1 critical (`next`), 10 high, 5 moderate |
| Unit / integration tests | ❌ None | No test files or test runner configured |
| CI/CD pipeline | ❌ None | No `.github/workflows` or GitLab CI |
| Security headers / middleware | ❌ None | No `middleware.js`, no CSP/HSTS config |
| Authentication | ❌ None | All Server Actions are public |
| Demo assets | ⚠️ Partial | `corgi.jpg` missing from `public/images/` |

**Commit baseline:** `29734af` — unchanged since the 2026-07-02 audit.

---

## Risk Register

### CRITICAL

#### C-01: Outdated Next.js with multiple known CVEs

| Field | Detail |
|-------|--------|
| **Component** | `next@15.1.6` |
| **Risk** | Critical supply-chain / runtime vulnerabilities including RCE in React Flight protocol (GHSA-9qr9-h5gf-34mp), Server Actions source exposure (GHSA-w37m-7fhw-fmv9), middleware authorization bypass (GHSA-f82v-jwr5-mffw), SSRF via middleware redirects (GHSA-4342-x723-ch2f), cache poisoning DoS (GHSA-67rr-84xm-4c7r), image optimization content injection (GHSA-xv57-4mr9-wg8v), HTTP request smuggling (GHSA-ggv3-7p47-pfv8), and 16 additional advisory paths bundled under the `next` package |
| **Impact** | Remote code execution, data exposure, denial of service depending on deployment configuration |
| **Likelihood** | High on any internet-facing deployment running this version |
| **Evidence** | `package.json` pins `"next": "15.1.6"`; `npm audit` reports critical severity with fix at `next@15.5.20` |
| **Recommendation** | Upgrade to **Next.js ≥ 15.5.20** (minimum safe patch within current major). Evaluate alignment with upstream template on Next.js 16.x. Align `eslint-config-next` to the same version. |
| **Effort** | Low — dependency bump + regression build |

---

### HIGH

#### H-01: Unauthenticated Server Actions allow arbitrary blob writes

| Field | Detail |
|-------|--------|
| **Component** | `app/blobs/actions.js` → `uploadShapeAction` |
| **Risk** | Any anonymous client can invoke the Server Action and write JSON to the Netlify Blob store. The blob key is derived from client-supplied `parameters.name`, enabling **key overwrite** of existing objects. |
| **Impact** | Data tampering, blob store exhaustion, storage cost abuse |
| **Likelihood** | High if uploads are enabled (`NEXT_PUBLIC_DISABLE_UPLOADS` ≠ `"true"`) |
| **Evidence** | `app/blobs/actions.js` lines 10–16 — no auth, no schema validation, key from client input |
| **Mitigation (demo)** | `uploadDisabled` flag disables UI and throws in the action when `NEXT_PUBLIC_DISABLE_UPLOADS=true` |
| **Recommendation** | For production: require authentication, validate/sanitize payload with a schema (e.g. Zod), enforce server-side key generation, add rate limiting and size caps |

#### H-02: Unauthenticated cache invalidation (DoS vector)

| Field | Detail |
|-------|--------|
| **Component** | `app/revalidation/page.jsx` → `revalidateWiki` Server Action |
| **Risk** | Public form triggers `revalidateTag('randomWiki')` with no auth, CAPTCHA, or rate limit |
| **Impact** | Repeated invalidation forces background rebuilds and upstream Wikipedia fetches — cache churn / DoS |
| **Likelihood** | Medium–High on a public deployment |
| **Evidence** | `app/revalidation/page.jsx` lines 41–44 |
| **Recommendation** | Protect with shared secret header, signed webhook, or authenticated admin route; add rate limiting |

#### H-03: No input sanitization on blob payloads

| Field | Detail |
|-------|--------|
| **Component** | `app/blobs/actions.js`, `app/blobs/list.jsx`, `app/blobs/renderer.jsx` |
| **Risk** | Arbitrary JSON stored and later rendered. SVG path is regenerated via `blobshape` (mitigates path injection), but `colors` flow into inline `style` attributes. Stored data is displayed as raw JSON in the UI. |
| **Impact** | Prototype pollution, CSS injection via color values if validation is absent, unexpected rendering if display logic changes |
| **Likelihood** | Medium |
| **Evidence** | Code comment at `app/blobs/actions.js:9`: *"Always be sanitizing data in real sites!"* — acknowledged but not implemented; `renderer.jsx` lines 20–21 apply client-stored colors |
| **Recommendation** | Validate shape parameters against a strict schema; reject unknown fields; cap JSON size; whitelist color values |

#### H-04: No CI/CD or automated security gates

| Field | Detail |
|-------|--------|
| **Component** | Repository infrastructure |
| **Risk** | Vulnerable dependencies and breaking changes can reach production undetected. No automated test or audit step on merge/deploy |
| **Impact** | Delayed detection of regressions and security issues |
| **Likelihood** | Certain over time |
| **Evidence** | No `.github/workflows/`, no test scripts in `package.json` |
| **Recommendation** | Add GitHub Actions (or GitLab CI): `npm ci`, `npm run lint`, `npm run build`, `npm audit --audit-level=high` |

---

### MEDIUM

#### M-01: Zero automated test coverage

| Field | Detail |
|-------|--------|
| **Component** | Entire codebase |
| **Risk** | No regression safety net for dependency upgrades (especially Next.js major/minor bumps) or refactors |
| **Impact** | Higher change failure rate; slower security patching |
| **Recommendation** | Add Vitest or Jest; minimum smoke tests for Server Actions, route handler, and build |

#### M-02: Transitive devDependency vulnerabilities

| Field | Detail |
|-------|--------|
| **Component** | `@typescript-eslint/*`, `minimatch`, `glob`, `cross-spawn`, `flatted`, etc. |
| **Risk** | 10 high-severity issues in dev toolchain (mostly ReDoS). Lower runtime exposure but affects developer/CI environments |
| **Recommendation** | Run `npm audit fix`; upgrade `eslint-config-next` with Next.js bump |

#### M-03: No security headers or middleware

| Field | Detail |
|-------|--------|
| **Component** | `next.config.js`, missing `middleware.js` |
| **Risk** | No CSP, HSTS, X-Frame-Options, or Referrer-Policy configured at the application layer |
| **Impact** | Increased XSS/clickjacking risk if untrusted content is introduced later |
| **Recommendation** | Add Next.js middleware or Netlify `_headers` with a baseline security header set |

#### M-04: External fetch without timeout or error handling

| Field | Detail |
|-------|--------|
| **Component** | `app/revalidation/page.jsx` → Wikipedia fetch |
| **Risk** | Server-side fetch to `en.wikipedia.org` has no explicit timeout, retry policy, or error boundary. Slow/failed upstream responses can hang or crash the page render |
| **Impact** | Degraded UX, potential serverless function timeout |
| **Recommendation** | Add `AbortSignal.timeout()`, try/catch, and fallback UI |

#### M-05: Client-side upload disable flag is bypassable

| Field | Detail |
|-------|--------|
| **Component** | `utils.js` → `uploadDisabled`, `app/blobs/new-shape.jsx` |
| **Risk** | UI disables the Upload button when `NEXT_PUBLIC_DISABLE_UPLOADS=true`, but a direct Server Action invocation bypasses the UI gate (server check still applies if env is set). `listShapesAction` and `getShapeAction` are never gated. |
| **Impact** | Low if env is correctly set in production; reads always exposed |
| **Recommendation** | Treat server-side check as the sole gate; gate read actions if blob data is sensitive |

#### M-06: Minimal Netlify configuration

| Field | Detail |
|-------|--------|
| **Component** | `netlify.toml` |
| **Risk** | Only build command/publish dir defined. No explicit runtime version pin, no redirect/header rules, no function timeout/memory config |
| **Impact** | Environment drift between local and deployed behavior |
| **Recommendation** | Document required Next Runtime v5; consider explicit edge function and function settings |

#### M-07: Missing Image CDN demo asset *(new this audit)*

| Field | Detail |
|-------|--------|
| **Component** | `app/image-cdn/page.jsx`, `public/images/` |
| **Risk** | Page references `/images/corgi.jpg` (lines 11, 73, 110) but the file is not present in the repository. Only `noise.svg`, `grid-bg.svg`, and `github-mark-white.svg` exist under `public/images/`. |
| **Impact** | Broken Image CDN demo; 404 on optimized image requests; misleading starter experience |
| **Likelihood** | Certain on current checkout |
| **Evidence** | `ls public/images/` — no `corgi.jpg` |
| **Recommendation** | Restore `corgi.jpg` from upstream template or replace with an existing asset |

---

### LOW

#### L-01: No rate limiting on public endpoints

| Field | Detail |
|-------|--------|
| **Component** | `/quotes/random`, Server Actions, form submission |
| **Risk** | Abuse of serverless invocations and blob list operations |
| **Recommendation** | Netlify rate limiting or edge-level throttling for production workloads |

#### L-02: Outdated browserslist data

| Field | Detail |
|-------|--------|
| **Component** | Build toolchain |
| **Risk** | Build warning: `caniuse-lite is outdated` — may affect autoprefixer targets |
| **Recommendation** | Run `npx update-browserslist-db@latest` periodically |

#### L-03: README version drift

| Field | Detail |
|-------|--------|
| **Component** | `README.md` |
| **Risk** | Documentation references "Next.js 14" while project uses 15.1.6 — onboarding confusion |
| **Recommendation** | Update README to reflect Next.js 15 |

---

### INFO (Accepted for Demo Scope)

| ID | Finding | Notes |
|----|---------|-------|
| I-01 | No authentication/authorization | Expected for a platform starter template |
| I-02 | No database layer | Blobs used as sole persistent store for demo |
| I-03 | Static markdown content rendered via `markdown-to-jsx` | All content is developer-authored strings — no user-supplied markdown |
| I-04 | Edge function geo-routing | Simple, read-only rewrite; no PII processed |
| I-05 | Renovate configured | Inherited from `netlify-templates/renovate-config`; Next.js bump pending |
| I-06 | Upstream stack divergence | `netlify-templates/next-platform-starter` main is on Next 16 / React 19; fork lags |

---

## Dependency Audit Detail

```
16 vulnerabilities (5 moderate, 10 high, 1 critical)

Critical:
  next@15.1.6 → fix: upgrade to 15.5.20 (23 advisory paths)

High (transitive, mostly dev):
  @typescript-eslint/*, minimatch, glob, cross-spawn, flatted, picomatch

Moderate:
  ajv, brace-expansion, js-yaml, postcss (via next), yaml
```

**Renovate status:** Config present (`renovate.json` extends `netlify-templates/renovate-config`). Last Next.js bump was to 15.1.6 (#107). A newer safe version (15.5.20+) is available but not yet merged. Latest published Next.js is 16.2.10.

---

## Security Surface Analysis

### Server Actions (attack surface)

| Action | File | Auth | Validation | Rate Limit |
|--------|------|------|------------|------------|
| `uploadShapeAction` | `app/blobs/actions.js` | ❌ | ❌ | ❌ |
| `listShapesAction` | `app/blobs/actions.js` | ❌ | N/A (read) | ❌ |
| `getShapeAction` | `app/blobs/actions.js` | ❌ | Key from client | ❌ |
| `revalidateWiki` | `app/revalidation/page.jsx` | ❌ | N/A | ❌ |

### Environment Variables

| Variable | Scope | Purpose |
|----------|-------|---------|
| `CONTEXT` | Server (Netlify-injected) | Build/runtime context detection |
| `NEXT_PUBLIC_DISABLE_UPLOADS` | Client + Server | Disable blob uploads |

No secrets management, `.env.example`, or runtime secret rotation patterns are present.

### External Dependencies (runtime)

| Service | Usage | Failure Mode |
|---------|-------|--------------|
| Wikipedia REST API | Random article for revalidation demo | Unhandled — page error |
| Netlify Blobs | Shape storage | Throws on disabled uploads |
| Netlify Forms | Feedback form | Client-side error display only |

---

## Prioritized Remediation Roadmap

### Immediate

1. **Upgrade Next.js to ≥ 15.5.20** — addresses critical CVE bundle (C-01)
2. **Run `npm audit fix`** for transitive dev dependency patches (M-02)
3. **Set `NEXT_PUBLIC_DISABLE_UPLOADS=true`** on any public demo deployment unless actively testing uploads
4. **Restore `public/images/corgi.jpg`** or update Image CDN demo references (M-07)

### Short-term (before production reuse)

5. Add authentication to all mutating Server Actions (H-01, H-02)
6. Implement Zod (or similar) schema validation for blob payloads (H-03)
7. Add CI pipeline: lint + build + audit (H-04)
8. Add security headers via middleware or `_headers` (M-03)

### Medium-term (operational maturity)

9. Introduce test suite with Server Action and route handler coverage (M-01)
10. Add fetch timeouts and error boundaries for external APIs (M-04)
11. Rate limiting on public endpoints (L-01)
12. Update README and document production hardening checklist (L-03)
13. Evaluate upstream merge from `netlify-templates/next-platform-starter` (Next 16 / React 19)

---

## Conclusion

The codebase remains **stable and functional** as a Netlify platform demonstration template. No architectural regressions were detected on `main` since the 2026-07-02 audit — the same four systemic gaps persist: **unauthenticated Server Actions**, **missing input validation**, **outdated Next.js with critical advisories**, and **no tests or CI/CD**. One new operational gap was identified: the **missing `corgi.jpg` demo asset**.

For its intended purpose (learning and deployment scaffolding), the current risk level is **acceptable with uploads disabled**. For any production fork handling user data or business logic, treat this report as a **pre-flight checklist** and complete the remediation roadmap before launch.

---

*Generated by Cursor Automation · Schedule: `0 4 * * *` · Next audit: 2026-07-04*
