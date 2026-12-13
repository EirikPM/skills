---
name: nextjs-architecture
description: Next.js App Router architecture - the server/client boundary as a security boundary, Data Access Layer with server-only, Server Action security, DTOs to the client, auth placement (never in layouts), proxy.ts limits, and NATS request-reply from the Next server. Use when structuring a Next.js app, writing Server Components/Actions, handling auth, or connecting the frontend to backend services.
---

# Next.js architecture (App Router, Next 16+)

Current facts that invalidate older advice: `middleware.ts` is now **`proxy.ts`** (Node runtime;
middleware is deprecated). `params`, `searchParams`, `cookies()`, `headers()` are **async — await
them**. Server Components are the default; client components are opt-in islands. When in doubt
about a current API, fetch the docs — this framework renames things.

## The server/client boundary is a security boundary

Server and Client Components run in **isolated module systems**. Everything that crosses the
boundary — props into a `"use client"` component, Server Action return values — is serialized
and must be treated as **published to the browser**.

- The same DTO rule as the Rust side (`rust-architecture`): never pass DB rows or full domain
  objects across the boundary. Map to a view model containing exactly what the UI renders.
- Push `"use client"` as deep as possible: interactive leaves, not layouts. Every module above a
  `"use client"` directive that it imports joins the browser bundle.
- Guard modules that must never leak: `import 'server-only'` at the top of the DAL, NATS client,
  and anything reading secrets → build error if a client bundle ever pulls it in.
- Only `NEXT_PUBLIC_`-prefixed env vars reach the browser — that prefix *is* a publication
  decision (see `configuration`). Everything else is server-only; only the DAL reads secrets.

## Data Access Layer (DAL)

All data access goes through one `server-only` library that (1) runs only on the server,
(2) performs the authorization check, (3) returns minimal DTOs:

```ts
// dal/godkjenninger.ts
import 'server-only';
import { cache } from 'react';

export const verifySession = cache(async () => {          // React.cache: once per request
  const cookie = (await cookies()).get('session')?.value;
  const session = await decrypt(cookie);
  if (!session?.userId) redirect('/login');
  return { userId: session.userId, rolle: session.rolle };
});

export async function hentGodkjenning(id: GodkjenningId): Promise<GodkjenningVisning> {
  const session = await verifySession();                  // authz INSIDE the DAL
  const g = await backend.hentGodkjenning(id);
  autoriser(session, g);                                  // ownership check — prevents IDOR
  return tilVisning(g);                                   // DTO: only what the UI needs
}
```

Auth placement rules (from the official guidance, and they surprise people):

- **Never auth-check in layouts** — layouts don't re-render on navigation (partial rendering)
  and can't stop nested segments from rendering into the payload.
- `proxy.ts` does **optimistic checks only** (read+decrypt the session cookie — no DB calls; it
  runs on every route including prefetches). It is not a security boundary.
- The real checks live in the DAL, as close to the data as possible; pages and leaf components
  call `verifySession()` and branch.

## Server Actions are public POST endpoints

Every exported action is callable by anyone with your build's action ID — even if no page
imports it. Page-level auth does not protect it. Therefore, in **every** action:

```ts
'use server';
export async function slettGodkjenning(formData: FormData) {
  const input = SlettSkjema.parse(Object.fromEntries(formData));  // 1. zod-parse ALL input
  const session = await verifySession();                          // 2. authenticate
  await dal.slettGodkjenning(session, input.id);                  // 3. authorize + act in DAL
  updateTag('godkjenninger');                                     // 4. invalidate
  return { success: true };                                       // 5. return minimum, never rows
}
```

Never trust `searchParams`/hidden fields for privileges (`isAdmin=true` is attacker input);
re-derive from the session. Rate-limit expensive actions. Keep actions thin — logic lives in the
DAL, the action is transport.

## NATS request-reply from the Next server

When Next talks to the Rust services over NATS, the Next server is just another NATS client —
and the boundary rules compose:

```ts
// dal/nats.ts
import 'server-only';
let conn: Promise<NatsConnection> | undefined;
export function nats(): Promise<NatsConnection> {
  return (conn ??= connect({ servers: process.env.NATS_URL! }));   // one connection per server process
}

export async function hentEier(orgnr: Organisasjonsnummer): Promise<EierVisning> {
  const nc = await nats();
  const svar = await nc.request(`eiere.hent.${orgnr}`, payload, { timeout: 3_000 }); // ALWAYS a timeout
  const dto = EierDto.parse(JSON.parse(sc.decode(svar.data)));     // zod-parse the reply — it's a boundary
  return tilVisning(dto);
}
```

- Singleton connection in a `server-only` module — never per-request connects, never from client
  code.
- Every request has an explicit timeout; a timeout maps to your standard error shape.
- Replies are parsed like any external data (`typescript-idiomatic`), and the Rust side's error
  contract (`{ error: code, trace_id }`) is decoded and surfaced with the trace id so a frontend
  error can be joined to backend logs (`observability`).
- Propagate trace context in NATS headers on the request, so one user action is one trace across
  Next and Rust.

## Data fetching shape

- Fetch on the server, in the component that needs it; `React.cache()`/fetch memoization dedupes
  within a request — don't thread data through props for "efficiency".
- Independent data: fetch in **parallel** (start promises, then await) — sequential awaits in a
  tree are the waterfall that makes pages feel slow.
- Stream with `<Suspense>`: static shell first, slow data later. Don't let one slow call block
  the route; don't `await` session/data at the top of a layout (blocks everything below).
- Don't call your own Route Handlers from Server Components (an extra HTTP hop to yourself —
  call the DAL directly). Route Handlers exist for *clients*: they are public endpoints with the
  same validate + authenticate + authorize obligations as actions.

## Review checklist

- [ ] Nothing sensitive crosses to `"use client"`: DTO-mapped props, `server-only` on DAL/NATS/secrets modules
- [ ] Every action & route handler: zod-parse → verifySession → authorize (ownership) → minimal return
- [ ] No auth in layouts; proxy.ts cookie-reads only; checks live in the DAL
- [ ] NATS: singleton server-only connection, timeouts everywhere, replies schema-parsed, trace headers propagated
- [ ] `"use client"` at the leaves; async `params`/`cookies()` awaited; no waterfalls where data is independent
