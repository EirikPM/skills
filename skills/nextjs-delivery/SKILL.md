---
name: nextjs-delivery
description: Shipping Next.js to production - current caching semantics and explicit revalidation, performance (images, fonts, bundles, waterfalls), error handling UX, observability and trace correlation with backend services, security hardening, production gates, and getting a test suite started from zero. Use when optimizing, caching, debugging production behavior, adding monitoring, or preparing a Next.js deploy.
---

# Next.js delivery (production)

Distilled from the official production checklist plus current (Next 16.3) semantics. Toolchain
notes that invalidate older advice: Turbopack is the default bundler; **`next lint` is removed**
(run ESLint yourself); `next build` no longer lints.

## The gates

Every step (see `incremental-delivery`) passes locally before commit:

```
npx tsc --noEmit && npx eslint . && npm run build
```

plus `npm test` once tests exist (below). CI runs exactly the same commands — green CI must mean
the same thing as "step done".

## Caching: be explicit, always

Current defaults (previous/standard model, which is what you run unless you've enabled
`cacheComponents`):

- **`fetch` is NOT cached by default.** Opt in per call: `fetch(url, { next: { revalidate: 300, tags: ['godkjenninger'] } })`
  or `cache: 'force-cache'`.
- GET Route Handlers: not cached by default. Client router cache for dynamic pages: 0.
- Non-`fetch` data (NATS request-reply, DB): not cached — wrap in `unstable_cache(fn, keys, { tags, revalidate })`
  when caching is wanted; `React.cache()` only dedupes within a single request.
- Invalidation: `revalidateTag(tag, 'max')` (the two-argument form — single-argument is
  deprecated) or `updateTag(tag)` in Server Actions for read-your-writes.
- The opt-in future: `cacheComponents: true` makes everything request-time by default with
  explicit `'use cache'` + `cacheLife()` — Next has announced this direction ("no hidden or
  implicit caching"). Either way the rule for you is the same: **every caching decision is
  written in the code, with a lifetime and a tag** — never assumed.

The caching bug class to hunt in review: data that must be fresh served stale (missing
invalidation after a mutation), and per-user data accidentally cached shared (session-dependent
fetch inside a cached scope).

## Performance

- **Images**: `next/image` always; `images.remotePatterns` (not `domains`); note current
  defaults — quality locked to 75, cache TTL 4h.
- **Fonts**: `next/font` — self-hosted, zero layout shift, no external request.
- **Third-party scripts**: `next/script` — deferred, off the main thread.
- **Bundle**: watch the client boundary (`"use client"` placement — see `nextjs-architecture`);
  lazy-load heavy client components (`next/dynamic`); analyze with `@next/bundle-analyzer` when
  the first-load JS number creeps.
- **Waterfalls**: the biggest real-world win — parallel fetches + `<Suspense>` streaming so slow
  data never blocks the shell.
- Measure before optimizing: `useReportWebVitals` → your analytics, Lighthouse for lab numbers,
  field Core Web Vitals for truth.

## Error handling UX

- `error.tsx` per segment (recovery UI with `reset()`), `global-error.tsx` as the last-resort
  boundary, `not-found.tsx` for 404s. Production builds redact server error messages to the
  client — the browser gets a `digest`; the full error is in the **server** log. Log it there
  with the digest and the trace id, so a user screenshot can be joined to the real error.
- Forms: Server Actions + `useActionState` — server-side validation errors returned as data
  (expected failures are values, not exceptions — same rule as both stacks' error skills).

## Observability

Same policy as everywhere (`observability`): IDs yes, secrets and personal content never — and
on the frontend the bar is higher because the *browser* is a log sink you don't control:

- Server side: JSON logs; wire OpenTelemetry via `instrumentation.ts`; propagate trace context
  on outgoing calls (HTTP headers, NATS headers) so one user action is one trace from browser →
  Next → Rust → Postgres.
- Client side: no `console.log` of user data in production code; error reporting
  (Sentry-style) configured to scrub payloads; analytics events carry ids and codes, never
  personal data.
- The backend error contract (`{ error: kind, message?, trace_id }`, where `kind` is e.g.
  `invalid`, `not_found` or `internal`) surfaces in the UI as a friendly message + the trace id —
  supportable errors without leaking internals.

## Security hardening (production checklist items)

- `.env*` git-ignored (see AGENTS.md "Sensitive files"); audit every `NEXT_PUBLIC_` var — the
  prefix publishes it.
- CSP headers against XSS/clickjacking; `httpOnly`+`secure`+`sameSite` session cookies.
- All the boundary rules from `nextjs-architecture` (actions validate + authorize, DAL,
  `server-only`) are the bulk of Next security — this checklist only adds the headers.
- Rate-limit expensive/abusable actions.

## Getting tests started from zero

Don't aim for coverage; aim for the highest-value tests first, in this order:

1. **Boundary schemas and pure logic** (Vitest): the zod schemas and every parse/decision
   function. Cheapest to write, catch the most, run in milliseconds — this is the functional
   core, same strategy as the Rust side (`rust-testing`).
2. **2–3 critical E2E flows** (Playwright): the money paths — log in, submit the central form,
   see the central data. These catch the integration breakage unit tests can't.
3. **Component tests** (Vitest + Testing Library) only for genuinely behavior-rich components —
   not snapshot-everything, which pins markup and tests nothing (the frontend edition of
   tautological tests).

Wire `npm test` into the gates the day the first test exists.

## Deploy notes

- `output: 'standalone'` for Docker images (minimal runtime, no node_modules copy).
- Node ≥ 20.9 required. Run `npm run build` + `npm run start` locally before shipping —
  dev mode hides caching and prerender behavior.
- After deploy: watch Web Vitals field data and the error digest rate, not just uptime.

## Review checklist

- [ ] Gates green: tsc, eslint, build (+ tests)
- [ ] Every cache opt-in explicit with lifetime + tag; invalidation paired with every mutation; no per-user data in shared caches
- [ ] next/image + next/font; no waterfall awaits; heavy client components lazy
- [ ] error.tsx/global-error.tsx present; server errors logged with digest + trace id
- [ ] No PII to browser console/analytics; trace propagation to backend wired
- [ ] NEXT_PUBLIC_ audit clean; CSP set; new tests added where step touched logic/boundaries
