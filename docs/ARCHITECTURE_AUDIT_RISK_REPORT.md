# Architecture Audit & Risk Report

**Project:** next-netlify-platform-starter  
**Repository:** HairAudit/next-platform-starter  
**Audit date:** 2026-06-22  
**Auditor:** Cursor Automation (scheduled cron)  
**Base commit:** `29734af` (`fix(deps): update nextjs monorepo to v15.1.6`)  
**Branch audited:** `main` (no delta since prior audit)

---

## Executive Summary

This repository is a **Netlify + Next.js 15 App Router demo/starter**, not a production SaaS application. It showcases Netlify primitives (Blobs, Edge Functions, Image CDN, Forms, on-demand revalidation) with minimal backend logic and no authentication layer.

**Overall risk posture: Medium–High for a public deployment; Low for local/demo use.**

The highest risks are **unpatched Next.js critical vulnerabilities** (including RCE and middleware authorization bypass advisories applicable to the installed version range) and **unauthenticated Server Actions** that mutate shared state (blob store, cache tags). These are acceptable for a template demo when uploads are disabled, but dangerous if copied into a production app without hardening.

| Area | Status | Risk |
|------|--------|------|
| Build | ✅ Passes | Low |
| Lint | ✅ Passes | Low |
| Dependency audit | ❌ 16 vulns (1 critical) | **Critical** |
| Authentication | ❌ None | High |
| Input validation | ❌ Minimal | High |
| CI/CD | ❌ None | Medium |
| Test coverage | ❌ None | Medium |
| Observability | ❌ None | Low–Medium |

---

## System Architecture

```mermaid
flowchart TB
    subgraph Client
        Browser[Browser / React Client Components]
    end

    subgraph Netlify
        CDN[Netlify CDN + Image CDN]
        Edge[Edge Function: geo rewrite]
        SSR[Next.js SSR / Serverless Functions]
        Blobs[(Netlify Blobs: shapes store)]
        Forms[Netlify Forms]
    end

    subgraph External
        Wiki[Wikipedia REST API]
    end

    Browser --> CDN
    Browser --> Edge
    Edge --> SSR
    Browser --> SSR
    SSR --> Blobs
    SSR --> Wiki
    Browser --> Forms
```

### Stack

| Layer | Technology |
|-------|------------|
| Framework | Next.js 15.1.6 (App Router) |
| UI | React 18.3.1, Tailwind CSS 3, daisyUI 4 |
| Hosting | Netlify (Next Runtime v5) |
| Storage | `@netlify/blobs` (store: `shapes`) |
| Edge | `netlify/edge-functions/rewrite.js` |
| Package manager | npm |

### Route Map

| Route | Rendering | Purpose |
|-------|-----------|---------|
| `/` | Static | Landing, runtime context, client-fetched quotes |
| `/blobs` | Static shell + Server Actions | Blob upload/list demo |
| `/revalidation` | Static + Server Action | On-demand cache tag invalidation |
| `/quotes/random` | Dynamic (`force-dynamic`) | JSON quote API |
| `/edge`, `/edge/australia`, `/edge/not-australia` | Static | Geo-routed edge demo |
| `/image-cdn` | Static | Image optimization demo |
| `/classics` | Static | Netlify Forms demo |

### Key Integration Points

1. **Server Actions** (`app/blobs/actions.js`, inline in `app/revalidation/page.jsx`) — run as Netlify serverless functions.
2. **Netlify Blobs** — strong-consistency store named `shapes`; keys are user-supplied shape names.
3. **Edge Function** — rewrites `/edge` to Australia or non-Australia page based on `context.geo.country.code`.
4. **External HTTP** — Wikipedia random article API fetched server-side with `revalidate: 60` and tag `randomWiki`.

---

## Risk Matrix

| ID | Finding | Severity | Likelihood | Impact | Priority |
|----|---------|----------|------------|--------|----------|
| R-01 | Next.js 15.1.6 — multiple CVEs incl. RCE (CVSS 10) | **Critical** | High (public deploy) | RCE, auth bypass, DoS | P0 |
| R-02 | Unauthenticated blob upload Server Action | High | Medium | Data pollution, storage abuse | P1 |
| R-03 | Unauthenticated `revalidateTag` Server Action | High | Medium | Cache stampede, DoS | P1 |
| R-04 | No blob input validation/sanitization | High | Medium | Injection, key collision, oversized payloads | P1 |
| R-05 | Unauthenticated blob list/read actions | Medium | High | Information disclosure | P2 |
| R-06 | No rate limiting on Server Actions or API routes | Medium | Medium | Abuse, cost amplification | P2 |
| R-07 | No CI/CD pipeline | Medium | High | Regressions ship undetected | P2 |
| R-08 | Zero automated tests | Medium | High | No safety net for changes | P2 |
| R-09 | No security headers in `netlify.toml` | Medium | Medium | XSS/clickjacking exposure | P2 |
| R-10 | No middleware / auth layer | Medium | N/A (by design) | Cannot protect routes or actions | P2 |
| R-11 | Transitive dev dependency vulnerabilities | Medium | Low (prod) | Dev environment risk | P3 |
| R-12 | No error boundaries / structured logging | Low | Medium | Poor incident response | P3 |
| R-13 | Outdated README (references Next.js 14) | Low | Low | Developer confusion | P4 |

---

## Detailed Findings

### R-01 — Critical Next.js Dependency Vulnerabilities (P0)

**Current:** `next@15.1.6`  
**Recommended minimum:** `next@15.5.19` (per `npm audit fix`)  
**Latest on npm:** `16.2.9`

`npm audit` reports **16 vulnerabilities** (5 moderate, 10 high, 1 critical). The direct `next` dependency alone is affected by **24 advisories**, including:

| Advisory | Severity | Title |
|----------|----------|-------|
| GHSA-9qr9-h5gf-34mp | **Critical** | RCE in React flight protocol (CVSS 10.0) |
| GHSA-f82v-jwr5-mffw | **Critical** | Authorization bypass in middleware (CVSS 9.1) |
| GHSA-c4j6-fc7j-m34r | High | SSRF via WebSocket upgrades (CVSS 8.6) |
| GHSA-67rr-84xm-4c7r | High | DoS via cache poisoning (CVSS 7.5) |
| GHSA-mwv6-3258-q52c | High | DoS with Server Components (CVSS 7.5) |
| GHSA-w37m-7fhw-fmv9 | Moderate | Server Actions source code exposure |

**Mitigation:** Upgrade `next` and `eslint-config-next` to `>=15.5.19`. Evaluate Renovate PRs or pin minimum safe version. Re-run `npm audit` after upgrade.

**Note:** This project has no `middleware.js`, so middleware-specific CVEs are lower immediate exposure—but the RCE and Server Components DoS advisories still apply to deployed Server Actions and RSC endpoints.

---

### R-02 — Unauthenticated Blob Upload (P1)

```10:16:app/blobs/actions.js
export async function uploadShapeAction({ parameters }) {
    if (uploadDisabled) throw new Error('Sorry, uploads are disabled');

    const key = parameters.name;
    await store().setJSON(key, parameters);
    console.log('Stored shape with parameters:', parameters, 'to key:', key);
}
```

- Any client can invoke `uploadShapeAction` when `NEXT_PUBLIC_DISABLE_UPLOADS` is not `"true"`.
- No authentication, authorization, CSRF token, or origin check.
- Blob key is taken directly from client-supplied `parameters.name` (collision/overwrite risk).
- The code itself acknowledges missing sanitization: `// Always be sanitizing data in real sites!`

**Mitigation for production forks:** Add auth (Netlify Identity, Clerk, etc.), validate/sanitize parameters schema, enforce key namespaces per user, add rate limits.

---

### R-03 — Unauthenticated Cache Revalidation (P1)

```41:44:app/revalidation/page.jsx
    async function revalidateWiki() {
        'use server';
        revalidateTag(tagName);
    }
```

- Any visitor can trigger `revalidateTag('randomWiki')` via the form, forcing background rebuilds.
- In a real CMS-backed app, this should be webhook-authenticated (shared secret, signed payload).

---

### R-04 — Missing Input Validation on Blob Data (P1)

`uploadShapeAction` accepts arbitrary `parameters` JSON with no schema validation:

- `edges`, `growth`, `colors`, `seed`, `name` are not bounded.
- Malicious `colors` or regenerated SVG paths could produce unexpected rendering (stored data is re-fed through `generateBlob` and rendered as SVG `d` attribute).
- No max payload size check before `setJSON`.

**Mitigation:** Use Zod or similar to validate shape parameters; reject unknown keys; cap string lengths and numeric ranges.

---

### R-05 — Unauthenticated Blob Enumeration (P2)

`listShapesAction` and `getShapeAction` expose all stored blob keys and contents without access control. Acceptable for a public demo store; not acceptable for multi-tenant data.

---

### R-06 — No Rate Limiting (P2)

Server Actions and `/quotes/random` have no throttling. A motivated actor could:

- Flood blob uploads (storage/cost).
- Hammer revalidation (compute/cost).
- Abuse dynamic route handler.

**Mitigation:** Netlify rate limiting, edge middleware, or upstream WAF rules.

---

### R-07 — No CI/CD (P2)

No `.github/workflows`, `.gitlab-ci.yml`, or equivalent detected.

- Build and lint are not enforced on PRs.
- Dependency updates rely on Renovate config (`renovate.json` extends `netlify-templates/renovate-config`) but no local CI validates merges.

**Mitigation:** Add pipeline running `npm ci`, `npm run lint`, `npm run build`, and `npm audit --audit-level=high`.

---

### R-08 — Zero Test Coverage (P2)

No unit, integration, or E2E tests. Critical paths untested:

- Blob Server Actions
- Quote route handler
- Edge function geo routing
- Revalidation flow

---

### R-09 — Missing Security Headers (P2)

`netlify.toml` contains only build config:

```1:3:netlify.toml
[build]
  publish = ".next"
  command = "npm run build"
```

No `[[headers]]` for CSP, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, or HSTS.

**Mitigation:** Add Netlify headers block or Next.js `headers()` in config.

---

### R-10 — No Authentication / Middleware (P2)

- No `middleware.js` / `middleware.ts`.
- No session, JWT, or API key validation anywhere.
- `utils.js` exposes `uploadDisabled` via public env var `NEXT_PUBLIC_DISABLE_UPLOADS` (client-readable).

This is intentional for a starter template but must not be copied into production without an auth layer.

---

### R-11 — Transitive Dependency Vulnerabilities (P3)

Non-direct packages flagged: `@typescript-eslint/*`, `ajv`, `brace-expansion`, `cross-spawn`, `minimatch`, `postcss` (dev chain). Lower production runtime risk; address via `npm audit fix` and dev dependency updates.

---

### R-12 — Observability Gaps (P3)

- No structured logging, APM, or error tracking (Sentry, etc.).
- Server Actions use `console.log` only.
- Client components swallow fetch errors silently (`random-quote.jsx`).

---

### R-13 — Documentation Drift (P4)

README still says "Next.js 14" while `package.json` pins Next.js 15.1.6. Minor but increases onboarding friction.

---

## Positive Observations

| Item | Notes |
|------|-------|
| App Router conventions | Clear separation of server/client components |
| Upload kill switch | `NEXT_PUBLIC_DISABLE_UPLOADS` disables uploads in demo |
| Strong blob consistency | `consistency: 'strong'` for read-after-write correctness |
| React Strict Mode | Enabled in `next.config.js` |
| ESLint | `next/core-web-vitals` config, passes clean |
| Env file hygiene | `.env*` gitignored |
| Renovate | Configured for automated dependency PRs |
| External links | `rel="noopener noreferrer"` on outbound anchors |
| No secrets in repo | No hardcoded API keys or credentials found |

---

## Verification Results (2026-06-22)

| Check | Command | Result |
|-------|---------|--------|
| Install | `npm install` | ✅ 422 packages |
| Build | `npm run build` | ✅ 11 routes compiled |
| Lint | `npm run lint` | ✅ No warnings or errors |
| Audit | `npm audit` | ❌ 16 vulnerabilities (1 critical) |

### Build Output Summary

- 10 static routes, 1 dynamic route (`/quotes/random`)
- First Load JS shared: 105 kB
- Browserslist DB outdated (warning only)

---

## Recommendations (Prioritized)

### P0 — Immediate

1. **Upgrade Next.js** to `>=15.5.19` (or latest 15.x patch) and matching `eslint-config-next`.
2. Re-run `npm audit` and confirm critical/high findings are resolved.

### P1 — Before any production use

3. Add authentication to all mutating Server Actions.
4. Validate blob upload payloads with a strict schema.
5. Protect `revalidateTag` with signed webhooks or admin-only auth.
6. Namespace blob keys (e.g., per-user prefix) to prevent overwrites.

### P2 — Operational maturity

7. Add CI pipeline: install → lint → build → audit.
8. Add security headers in `netlify.toml`.
9. Introduce rate limiting on Server Actions and API routes.
10. Add basic integration tests for blob actions and quote route.

### P3 — Maintenance

11. Update README to reflect Next.js 15.
12. Add error tracking and structured server logging.
13. Run `npx update-browserslist-db@latest` periodically.

---

## Change Log vs. Prior Audit (2026-06-21)

| Item | Prior | Current |
|------|-------|---------|
| Base commit | `29734af` | `29734af` (unchanged) |
| Next.js version | 15.1.6 | 15.1.6 |
| npm audit count | 16 vulns | 16 vulns |
| Build / lint | Pass | Pass |
| New code changes | — | None (report only) |

**Conclusion:** Codebase is stable since the last audit. Risk profile is unchanged. The **P0 Next.js upgrade** remains the top actionable item.

---

## Appendix: File Inventory

| Path | Role |
|------|------|
| `app/blobs/actions.js` | Blob CRUD Server Actions |
| `app/blobs/generator.js` | Shape parameter generation |
| `app/revalidation/page.jsx` | Cache revalidation demo |
| `app/quotes/random/route.js` | Dynamic quote API |
| `netlify/edge-functions/rewrite.js` | Geo-based edge rewrite |
| `utils.js` | Shared helpers, upload disable flag |
| `components/feedback-form.jsx` | Netlify Forms client submit |
| `public/__forms.html` | Static form detection stub |

---

*Report generated by automated architecture audit. Next scheduled run: daily at 04:00 UTC.*
