---
name: typescript-idiomatic
description: Idiomatic TypeScript for applications - strict tsconfig and typescript-eslint baseline, unknown over any, discriminated unions with exhaustiveness, branded types, parse-don't-validate at boundaries with zod, async/promise correctness, and the handbook do's and don'ts. Use when writing or reviewing TypeScript, designing types, configuring tsconfig/eslint, or typing API boundaries.
---

# Idiomatic TypeScript (applications)

The philosophy mirrors the Rust skills: **types carry the invariants, boundaries parse, the
compiler is the reviewer**. Current toolchain (2026): TypeScript 7 (the native compiler — `tsc`
is now the Go port; type semantics identical to 6.0); `strict` is the default but is still set
explicitly. Note: typed-lint tooling (typescript-eslint) runs against the TS 6 API until 7.1 —
follow typescript-eslint's own docs, don't fight it.

## tsconfig baseline

Next.js generates the base; layer the strictness on top (this is the current `tsc --init`
recommendation set):

```jsonc
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,      // arr[i] is T | undefined — the TS analog of bounds honesty
    "exactOptionalPropertyTypes": true,    // "absent" ≠ "set to undefined"
    "verbatimModuleSyntax": true,          // forces `import type`; safe single-file transpilation
    "noUncheckedSideEffectImports": true,
    "moduleDetection": "force",
    "skipLibCheck": true
  }
}
```

`noUncheckedIndexedAccess` and `exactOptionalPropertyTypes` are NOT part of `strict` — they must
be enabled explicitly, and they are where most real bugs hide.

## typescript-eslint baseline

Flat config, typed linting:

```js
// eslint.config.mjs
import tseslint from 'typescript-eslint';
export default tseslint.config(
  ...tseslint.configs.strictTypeChecked,     // or recommendedTypeChecked to start
  ...tseslint.configs.stylisticTypeChecked,
  { languageOptions: { parserOptions: { projectService: true, tsconfigRootDir: import.meta.dirname } } },
  { rules: { '@typescript-eslint/switch-exhaustiveness-check': 'error' } },  // not in any preset!
);
```

The rules that pay rent daily: `no-floating-promises` (dropped async errors),
`no-misused-promises` (async fn where void expected), the `no-unsafe-*` family (stops `any` from
propagating), `only-throw-error`, `switch-exhaustiveness-check` (enable manually),
`no-unnecessary-condition` (dead branches = wrong types).

## Types carry the invariants

- **`unknown`, never `any`.** `any` turns off checking for everything it touches; `unknown`
  forces narrowing before use. `any` is acceptable only mid-migration.
- **Discriminated unions are your Rust enums** — with compile-time exhaustiveness:

  ```ts
  type IngestBeslutning =
    | { type: 'settInn'; godkjenning: NyGodkjenning }
    | { type: 'oppdater'; id: GodkjenningId; endring: Endring }
    | { type: 'ignorer'; årsak: IgnorerÅrsak };

  switch (beslutning.type) {
    case 'settInn':  /* ... */ break;
    case 'oppdater': /* ... */ break;
    case 'ignorer':  /* ... */ break;
    default: beslutning satisfies never;   // new variant ⇒ compile error here
  }
  ```

- **Branded types are your newtypes** — a `string` that has been validated is a different type
  from a `string` that hasn't:

  ```ts
  type Organisasjonsnummer = string & { readonly __brand: 'Organisasjonsnummer' };
  function parseOrganisasjonsnummer(input: string): Organisasjonsnummer {
    if (!/^\d{9}$/.test(input)) throw new UgyldigOrganisasjonsnummerError(input.length);
    return input as Organisasjonsnummer;   // the ONE place the assertion is allowed
  }
  ```

- Model states, not flags: `{ status: 'lastet'; data: T } | { status: 'feil'; kode: string } |
  { status: 'laster' }` — never `{ loading: boolean; error?: string; data?: T }` (which allows
  all the impossible combinations).
- `readonly` arrays/properties by default; `as const` for literal fixtures; `satisfies` to check
  a value against a type *without* widening it.

## Parse, don't validate — zod at every boundary

External data is `unknown` until a schema says otherwise. This applies to REST responses, NATS
request-reply payloads, form input, route params and env vars alike:

```ts
const GodkjenningDto = z.object({
  orgnr: z.string().regex(/^\d{9}$/),
  gyldigFra: z.string().date(),
  gyldigTil: z.string().date().nullable(),
});
type GodkjenningDto = z.infer<typeof GodkjenningDto>;   // type derived FROM the schema

const dto = GodkjenningDto.parse(await res.json());      // throws structured ZodError
// or .safeParse() → discriminated union { success: true, data } | { success: false, error }
```

**Never `as` at a boundary.** `const data = await res.json() as Godkjenning` is an unchecked
claim — the TS equivalent of bypassing a Rust constructor. `as` is for the inside of a parse
function, nowhere else. Same for `!` (non-null assertion): prefer narrowing; if you must assert,
you must be able to write the comment proving it.

## Async correctness

- Every promise is awaited, returned, or explicitly `void`-ed with a comment —
  `no-floating-promises` enforces; dropped promises are TS's silent-error class.
- Timeouts on every external call (`AbortSignal.timeout(ms)` to fetch; explicit timeout on NATS
  requests) — same rule as the Rust `rust-async` skill: no unbounded await on another system.
- `Promise.all` for independent work (waterfalls are the #1 self-inflicted latency bug);
  `Promise.allSettled` when partial failure is acceptable.
- Throw only `Error` subclasses, and **preserve the chain with `cause`** — the TS analog of
  Rust's `#[source]`:

  ```ts
  catch (e) { throw new Error(`failed to save approval ${godkjenning.id}`, { cause: e }); }
  ```

  Expected failures in app logic can instead return a discriminated union result — mirror the
  Rust rule: bugs throw, expected failures are values.

## Handbook do's and don'ts (distilled)

- Never `Number`/`String`/`Boolean`/`Object` — always `number`/`string`/`boolean`/`object`.
- Callbacks whose return is ignored: type it `() => void`, not `() => any` (void stops the
  caller from using the value).
- Callback parameters non-optional — a callback may always ignore trailing args.
- Prefer union types over overloads (`f(x: number | string)`, not two overloads); when
  overloads are needed, order them **specific first** — TS picks the first match.
- No generic type parameters that appear only once — they add no relationship, only noise.

## Review checklist

- [ ] tsconfig has the baseline flags; eslint typed configs active; zero `eslint-disable` without reason
- [ ] No `any`, no `as` outside parse functions, no `!` without a proof comment
- [ ] External data zod-parsed at the boundary; types derived via `z.infer`
- [ ] Unions model states; `satisfies never` exhaustiveness on every discriminant switch
- [ ] No floating promises; timeouts on external calls; `cause` chains preserved
- [ ] Domain names Norwegian, technical English — same convention as the Rust side
