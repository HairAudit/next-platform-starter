# Architecture Audit & Risk Report

**Repository:** `next-netlify-platform-starter` (HairAudit/next-platform-starter)  
**Audit date:** 2026-08-09  
**Branch audited:** `main` (commit `29734af`)  
**Auditor:** Cursor Cloud Agent (scheduled automation)  
**Scope:** Full application architecture — routes, components, server actions, API handlers, Netlify integrations, dependencies, deployment configuration

---

## Executive Summary

This repository is a **Next.js 15 + Netlify platform starter template** that demonstrates Netlify Core Primitives (Blobs, Edge Functions, Image CDN, Forms, ISR/revalidation) alongside standard App Router patterns. It is architecturally sound as a **demo/showcase**, but carries **significant inherited risk** if used as a foundation for a production application without hardening.

### Risk posture at a glance

| Severity | Count | Summary |
|----------|-------|---------|
| **Critical** | 2 | Outdated Next.js with known RCE; unauthenticated state-mutating server actions |
| **High** | 6 | Public cache invalidation, unvalidated blob storage, dependency CVEs, missing error boundaries |
| **Medium** | 7 | No auth layer, no rate limiting, no tests/CI, isomorphic utils mixing, external font loading |
| **Low** | 5 | Documentation drift, console logging, dead code, minor validation gaps |

### Top 5 immediate actions

1. **Upgrade Next.js** from `15.1.6` to `>=15.5.21` (addresses 1 critical + multiple high CVEs).
2. **Add authentication** before any server action that mutates state (blob writes, `revalidateTag`).
3. **Validate blob payloads** with a schema (e.g. Zod) and enforce quotas/TTL.
4. **Add `error.js` boundaries** at root and feature route levels.
5. **Protect on-demand revalidation** with a shared secret or signed webhook — not a public form.

---

## 1. System Architecture

### 1.1 Technology stack

| Layer | Technology | Version |
|-------|-----------|---------|
| Framework | Next.js (App Router) | 15.1.6 |
| UI | React | 18.3.1 |
| Styling | Tailwind CSS + daisyUI | 3.4.x / 4.12.x |
| Platform | Netlify (Next Runtime v5) | — |
| Storage | @netlify/blobs | ^8.1.0 |
| Language | JavaScript (no TypeScript) | — |

### 1.2 High-level architecture

```mermaid
flowchart TB
    subgraph Client["Browser"]
        RC[RandomQuote]
        FF[FeedbackForm]
        SE[ShapeEditor]
        IWO[ImageWithSizeOverlay]
    end

    subgraph Netlify["Netlify Platform"]
        EF[Edge Function<br/>/edge geo-rewrite]
        CDN[Image CDN<br/>/.netlify/images]
        NF[Netlify Forms<br/>/__forms.html]
        Blobs[(Blob Store<br/>shapes)]
        Cache[Fine-grained Cache]
    end

    subgraph NextJS["Next.js App (Serverless Functions)"]
        Pages[Server Pages<br/>app/**/page.jsx]
        SA[Server Actions<br/>blobs/actions.js<br/>revalidateWiki]
        RH[Route Handler<br/>/quotes/random]
    end

    subgraph External["External Services"]
        Wiki[Wikipedia API]
        GFonts[Google Fonts CDN]
    end

    RC -->|fetch GET| RH
    FF -->|POST| NF
    SE -->|Server Actions| SA
    SA --> Blobs
    Pages --> Wiki
    Pages --> Cache
    SA --> Cache
    EF --> Pages
    Pages --> CDN
    IWO --> CDN
    Pages --> GFonts
```

### 1.3 Route inventory

| Path | Type | Rendering | Data source |
|------|------|-----------|-------------|
| `/` | Page | Server + client hybrid | `process.env.CONTEXT`, `/quotes/random` |
| `/classics` | Page | Server | Netlify Forms (client POST) |
| `/revalidation` | Page | Server (async) | Wikipedia API + ISR cache tags |
| `/image-cdn` | Page | Server + client | `next/image`, Netlify Image CDN |
| `/edge` | Page | Server | Edge Function geo-rewrite fallback |
| `/edge/australia` | Page | Server | Static (AU destination) |
| `/edge/not-australia` | Page | Server | Static (non-AU destination) |
| `/blobs` | Page | Server + client | Netlify Blobs via Server Actions |
| `/quotes/random` | Route Handler | `force-dynamic` | `data/quotes.json` |

### 1.4 Server vs. client boundaries

**Server-only modules:**
- `app/blobs/actions.js` (`'use server'`)
- Inline `revalidateWiki` in `app/revalidation/page.jsx`
- Most page components and shared components (`header`, `footer`, `markdown`, `card`, etc.)

**Client components (`'use client'`):**
- `components/random-quote.jsx` — fetches quote on mount
- `components/feedback-form.jsx` — Netlify Forms AJAX submission
- `components/submit-button.jsx` — `useFormStatus` for revalidation form
- `app/blobs/editor.jsx`, `list.jsx`, `new-shape.jsx` — blob CRUD UI
- `app/image-cdn/image-with-size-overlay.jsx` — Performance API overlay

**Boundary concern:** `utils.js` mixes server-only (`getNetlifyContext`), client-only (`getResourceSize`), and shared helpers in a single isomorphic module. Accidental import of server utilities into client bundles is a latent risk.

### 1.5 Missing infrastructure patterns

| Pattern | Status | Risk |
|---------|--------|------|
| `middleware.js` | Absent | No request-level auth, rate limiting, or geo logic in Next.js layer |
| `error.js` | Absent | Unhandled errors crash entire page segments |
| `loading.js` | Absent | No streaming/skeleton UI for slow fetches |
| `not-found.js` | Absent | Default 404 only |
| Authentication | Absent | All routes and actions are public |
| Tests / CI | Absent | No automated regression or security gates |
| `.env.example` | Absent | Undocumented environment contract |

---

## 2. Risk Register

### 2.1 Critical risks

#### R-001: Next.js 15.1.6 — known critical vulnerabilities

| Field | Detail |
|-------|--------|
| **Category** | Dependency / Security |
| **Likelihood** | High (public internet-facing deployment) |
| **Impact** | Critical (RCE, auth bypass, DoS) |
| **Evidence** | `package.json` pins `next@15.1.6`; `npm audit` reports 18 vulnerabilities (1 critical, 15 high) |

Notable advisories affecting the pinned version:

| Advisory | Severity | Title |
|----------|----------|-------|
| GHSA-9qr9-h5gf-34mp | Critical | RCE in React flight protocol |
| GHSA-f82v-jwr5-mffw | High | Middleware authorization bypass |
| GHSA-67rr-84xm-4c7r | High | DoS via cache poisoning |
| GHSA-w37m-7fhw-fmv9 | Moderate | Server Actions source code exposure |
| GHSA-m99w-x7hq-7vfj | Moderate | DoS via Server Actions |
| GHSA-g5qg-72qw-gw5v | Moderate | Image Optimization cache key confusion |

**Remediation:** Upgrade to `next@>=15.5.21`. Run `npm audit fix` for transitive dev-dependency issues.

---

#### R-002: Unauthenticated blob storage server actions

| Field | Detail |
|-------|--------|
| **Category** | Security / Architecture |
| **Likelihood** | High (actions callable by any visitor) |
| **Impact** | Critical (storage exhaustion, data poisoning, enumeration) |
| **Evidence** | `app/blobs/actions.js` |

```9:16:app/blobs/actions.js
// Always be sanitizing data in real sites!
export async function uploadShapeAction({ parameters }) {
    if (uploadDisabled) throw new Error('Sorry, uploads are disabled');

    const key = parameters.name;
    await store().setJSON(key, parameters);
    console.log('Stored shape with parameters:', parameters, 'to key:', key);
}
```

**Issues:**
- No authentication or authorization
- No input schema validation (acknowledged in comment)
- Client controls blob key (`parameters.name`)
- `listShapesAction` enumerates all keys; `getShapeAction` reads any key
- Upload kill-switch (`NEXT_PUBLIC_DISABLE_UPLOADS`) is client-visible and bypassable via direct action invocation
- No size limits, quotas, or TTL/cleanup

**Remediation:** Add auth, Zod schema validation, key allowlisting, per-user namespaces, storage quotas, and server-only feature flags.

---

### 2.2 High risks

#### R-003: Public on-demand cache revalidation

| Field | Detail |
|-------|--------|
| **Category** | Security / Availability |
| **Likelihood** | High |
| **Impact** | High (cache invalidation abuse, cost amplification) |
| **Evidence** | `app/revalidation/page.jsx` lines 40–44 |

```40:44:app/revalidation/page.jsx
export default async function Page() {
    async function revalidateWiki() {
        'use server';
        revalidateTag(tagName);
    }
```

Any visitor can trigger `revalidateTag('randomWiki')` via the public form. In production this pattern enables repeated background rebuilds and increased function invocations.

**Remediation:** Protect with `REVALIDATION_SECRET` header check, signed webhook, or admin-only auth.

---

#### R-004: External fetch failures crash pages

| Field | Detail |
|-------|--------|
| **Category** | Resilience |
| **Likelihood** | Medium |
| **Impact** | High (full page 500) |
| **Evidence** | `app/revalidation/page.jsx` lines 58–63 |

```58:63:app/revalidation/page.jsx
async function RandomWikiArticle() {
    const randomWiki = await fetch(randomWikiUrl, {
        next: { revalidate: revalidateTTL, tags: [tagName] }
    });

    const content = await randomWiki.json();
```

No `response.ok` check. Wikipedia downtime or rate limiting causes unhandled errors with no `error.js` fallback.

**Remediation:** Add response validation, fallback UI, and `app/revalidation/error.js`.

---

#### R-005: Unhandled promise rejections in blob client

| Field | Detail |
|-------|--------|
| **Category** | Resilience |
| **Likelihood** | Medium |
| **Impact** | Medium–High (broken UI, silent failures) |
| **Evidence** | `app/blobs/list.jsx`, `app/blobs/new-shape.jsx` |

`listShapesAction()` and `getShapeAction()` calls have no `.catch()` handlers. Upload failures in `new-shape.jsx` are similarly unhandled.

**Remediation:** Add error states and user-visible feedback; wrap server action calls in try/catch.

---

#### R-006: No rate limiting on public endpoints

| Field | Detail |
|-------|--------|
| **Category** | Security / Availability |
| **Likelihood** | Medium |
| **Impact** | High (DoS, cost runaway on Netlify) |
| **Affected surfaces** | Server Actions, `/quotes/random`, blob operations, revalidation |

**Remediation:** Netlify Edge middleware, WAF rules, or upstream rate limiting.

---

#### R-007: Transitive dependency vulnerabilities (dev chain)

| Field | Detail |
|-------|--------|
| **Category** | Dependency |
| **Likelihood** | Low (mostly dev-time) |
| **Impact** | Medium |
| **Evidence** | `npm audit`: 15 high in `@typescript-eslint/*`, `minimatch`, `brace-expansion` |

Primarily affects lint tooling, not runtime — but should be resolved via `npm audit fix`.

---

#### R-008: Sharp / image optimizer CVEs (transitive via Next.js)

| Field | Detail |
|-------|--------|
| **Category** | Dependency |
| **Likelihood** | Medium (image routes active) |
| **Impact** | High (DoS via image optimization) |
| **Evidence** | Transitive `sharp` advisories via `next` |

Resolved by Next.js upgrade per R-001.

---

### 2.3 Medium risks

#### R-009: No authentication layer

Entire application is publicly accessible. Acceptable for a demo; unacceptable for production without adding Netlify Identity, OAuth, or custom session management.

#### R-010: Isomorphic `utils.js` module

```8:21:utils.js
export function getResourceSize(url) {
    const entry = window?.performance?.getEntriesByName(url)?.[0];
    // ...
}

export function getNetlifyContext() {
    return process.env.CONTEXT;
}
```

Server env reads and browser Performance API in one file. Risk of accidental cross-boundary imports as the codebase grows.

**Remediation:** Split into `utils.server.js` and `utils.client.js`.

#### R-011: Google Fonts loaded from external CDN

`styles/globals.css` imports `fonts.googleapis.com`. Privacy/GDPR consideration; also adds external dependency and potential render-blocking.

#### R-012: No automated testing or CI

No test suite, no `.github/workflows/`, no pre-deploy quality gates. Regressions and security issues will not be caught automatically.

#### R-013: Netlify Forms — minimal client-side validation

```43:45:components/feedback-form.jsx
<input name="name" type="text" placeholder="Name" required className="input input-bordered" />
<input name="email" type="text" placeholder="Email (optional)" className="input input-bordered" />
<input name="message" type="text" placeholder="Message" required className="input input-bordered" />
```

Email field uses `type="text"` instead of `type="email"`. No server-side validation. Spam protection relies entirely on Netlify's built-in filtering.

#### R-014: Module-scope environment evaluation

```28:28:app/page.jsx
const ctx = getNetlifyContext();
```

`ctx` is evaluated at module import time, not per-request. Can produce stale or build-time-baked values depending on rendering mode.

#### R-015: Blob store has no lifecycle management

Demo uploads accumulate indefinitely with no TTL, cleanup job, or storage monitoring.

---

### 2.4 Low risks

| ID | Risk | Detail |
|----|------|--------|
| R-016 | README documents Next.js 14 | `package.json` has 15.1.6 |
| R-017 | Console logging in production paths | `actions.js:15`, `list.jsx:13` |
| R-018 | Dead code | Empty `cards` array, commented `CardsGrid` in `page.jsx` |
| R-019 | `ErrorIcon(success)` misleading signature | `feedback-form.jsx:84` — unused parameter |
| R-020 | `ShapeRenderer` lacks `'use client'` directive | Works today via client-only imports; fragile if reused server-side |

---

## 3. Security Assessment

### 3.1 Authentication & authorization

| Control | Status |
|---------|--------|
| User authentication | ❌ Not implemented |
| Role-based access | ❌ Not implemented |
| API key / token validation | ❌ Not implemented |
| Server Action authorization | ❌ Public |

### 3.2 Input validation

| Surface | Validation | Risk |
|---------|------------|------|
| Blob upload | None | High |
| Blob read key | None | Medium |
| Feedback form | HTML `required` only | Low |
| Wikipedia response | None (trusted external) | Low |
| Quote API | Static data, no user input | None |

### 3.3 XSS analysis

| Vector | Risk | Notes |
|--------|------|-------|
| `markdown-to-jsx` | Low | Developer-authored constants only |
| Quote text rendering | Low | React escapes JSX text nodes |
| Blob JSON display | Low | `JSON.stringify` in text node |
| SVG path from blob data | Low–Medium | `d={svgPath}` — limited attack surface |
| `dangerouslySetInnerHTML` | None | Not used anywhere |

### 3.4 CSRF

| Mechanism | Protection |
|-----------|------------|
| Next.js Server Actions | Framework origin verification |
| Netlify Forms POST | Netlify spam/honeypot (no explicit CSRF token) |
| GET `/quotes/random` | N/A (read-only) |

### 3.5 SSRF / open redirect

- Wikipedia fetch: hardcoded URL ✅
- Edge Function rewrite: hardcoded paths ✅
- Image CDN: hardcoded `/images/corgi.jpg` ✅

### 3.6 Secrets management

- No secrets committed to repository ✅
- `.gitignore` excludes `.env*` (but no `.env.example` provided)
- Only env vars: `CONTEXT` (Netlify-injected), `NEXT_PUBLIC_DISABLE_UPLOADS` (public flag)

---

## 4. Dependency Audit

**Run:** `npm audit` on 2026-08-09

| Severity | Count |
|----------|-------|
| Critical | 1 |
| High | 15 |
| Moderate | 2 |
| Low | 0 |
| **Total** | **18** |

### Direct dependencies

| Package | Version | Concern |
|---------|---------|---------|
| `next` | 15.1.6 | **Critical** — multiple CVEs; upgrade urgently |
| `react` / `react-dom` | 18.3.1 | Stable; React 19 available |
| `eslint` | 8.57.1 | ESLint 8 is EOL |
| `@netlify/blobs` | ^8.1.0 | Stable platform SDK |
| `bright` | ^0.8.5 | Pre-1.0 syntax highlighter |
| `markdown-to-jsx` | ^7.4.5 | HTML passthrough defaults matter if user content added |
| `blobshape` | ^1.0.0 | Niche, low maintenance risk for demo |

### Renovate status

`renovate.json` extends `netlify-templates/renovate-config`. Dependency updates are automated via Renovate PRs, but the current Next.js pin at 15.1.6 lags behind security-patched releases.

---

## 5. Deployment & Operations

### 5.1 Build configuration

**`netlify.toml`:**
```toml
[build]
  publish = ".next"
  command = "npm run build"
```

Minimal — Edge Functions auto-discovered from `netlify/edge-functions/`. No explicit headers, redirects, or environment variable declarations.

**`next.config.js`:**
```js
const nextConfig = { reactStrictMode: true };
```

No `images.remotePatterns`, security headers, or redirects configured.

### 5.2 Local development requirements

- Requires `netlify-cli` + `netlify dev` (not plain `next dev`) for full platform parity
- Port: `localhost:8888`
- `netlify link` recommended for runtime version alignment

### 5.3 Observability

| Capability | Status |
|------------|--------|
| Structured logging | ❌ `console.log` only |
| Error tracking (Sentry, etc.) | ❌ |
| Performance monitoring | ❌ |
| Health check endpoint | ❌ |
| Blob storage metrics | ❌ |

### 5.4 Netlify platform integrations

| Integration | Implementation | Production readiness |
|-------------|---------------|---------------------|
| Netlify Blobs | `app/blobs/actions.js` | Demo only — needs auth + validation |
| Edge Functions | `netlify/edge-functions/rewrite.js` | Demo — geo rewrite works as designed |
| Image CDN | `app/image-cdn/page.jsx` | Demo — functional |
| Netlify Forms | `public/__forms.html` + client POST | Requires manual enablement in Netlify UI |
| ISR / cache tags | `app/revalidation/page.jsx` | Demo — revalidation endpoint unprotected |

---

## 6. Data Flow Deep Dive

### 6.1 Home page quote fetch

```
Browser (RandomQuote) → GET /quotes/random → quotes.json (static import)
```

- `force-dynamic` prevents response caching
- Deployed as Netlify Serverless Function
- No authentication, no rate limiting
- Client shows "Loading..." indefinitely on failure (no error UI)

### 6.2 Blob upload flow

```
Browser (NewShape) → uploadShapeAction (Server Action) → @netlify/blobs store "shapes"
                              ↓
Browser (StoredBlobsList) → listShapesAction / getShapeAction
```

- Strong consistency store
- Key = client-generated `uniqueName()` (adjective-animal-number)
- `lastMutationTime` state triggers list refresh after upload

### 6.3 Revalidation flow

```
Server render → fetch(Wikipedia) with { revalidate: 60, tags: ['randomWiki'] }
User click → revalidateWiki() → revalidateTag('randomWiki')
Next request → background rebuild (stale-while-revalidate)
```

### 6.4 Edge geo-rewrite

```
GET /edge → Edge Function checks context.geo.country.code
  → AU: rewrite to /edge/australia
  → Other: rewrite to /edge/not-australia
```

Requires Netlify deployment or `netlify dev`; otherwise serves fallback page at `/edge`.

---

## 7. Remediation Roadmap

### Phase 1 — Immediate (security-critical)

| Priority | Action | Addresses |
|----------|--------|-----------|
| P0 | Upgrade `next` to `>=15.5.21` | R-001, R-008 |
| P0 | Add auth to blob server actions | R-002 |
| P0 | Add Zod validation to blob payloads | R-002 |
| P1 | Protect `revalidateTag` with secret | R-003 |
| P1 | Run `npm audit fix` | R-007 |

### Phase 2 — Short-term (resilience)

| Priority | Action | Addresses |
|----------|--------|-----------|
| P1 | Add `app/error.js` and route-level error boundaries | R-004, R-005 |
| P1 | Add fetch error handling in revalidation page | R-004 |
| P2 | Add error states to blob client components | R-005 |
| P2 | Add rate limiting (middleware or Netlify WAF) | R-006 |
| P2 | Split `utils.js` into server/client modules | R-010 |

### Phase 3 — Medium-term (production readiness)

| Priority | Action | Addresses |
|----------|--------|-----------|
| P2 | Add test suite + CI pipeline | R-012 |
| P2 | Add `.env.example` with documented variables | R-006 |
| P2 | Implement blob TTL/cleanup | R-015 |
| P3 | Self-host fonts or use `next/font` | R-011 |
| P3 | Add observability (structured logging, error tracking) | Operations |
| P3 | Update README to reflect Next.js 15 | R-016 |

---

## 8. Appendix

### A. Files audited (37 source files)

**`app/`** — 16 files: layout, 7 pages, 1 route handler, 4 blob modules, 1 image overlay, 1 edge explainer  
**`components/`** — 11 files  
**`netlify/`** — 1 edge function  
**`data/`** — 1 JSON file  
**`public/`** — 6 static assets + forms stub  
**Root** — `utils.js`, config files

### B. Environment variables

| Variable | Scope | Purpose |
|----------|-------|---------|
| `CONTEXT` | Server (Netlify-injected) | Build/deploy context (`dev`, `production`, `deploy-preview`) |
| `NEXT_PUBLIC_DISABLE_UPLOADS` | Public (client + server) | Kill-switch for blob uploads |

### C. Audit methodology

1. Static analysis of all source files in `app/`, `components/`, `netlify/`, `data/`, `public/`, and root config
2. Server/client boundary mapping
3. `npm audit` for dependency vulnerabilities
4. Security review: auth, input validation, XSS, CSRF, SSRF, secrets
5. Operational review: error handling, observability, CI/CD, deployment config
6. Architecture diagram and data flow tracing

### D. Audit history

| Date | Branch | Commit | Report |
|------|--------|--------|--------|
| 2026-08-09 | `main` | `29734af` | Initial full audit (this document) |

---

*This report is generated by a scheduled Cursor Cloud Agent automation. Re-run after significant architectural changes or at least monthly.*
