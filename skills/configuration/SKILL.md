---
name: configuration
description: What belongs in environment variables vs in application code - the varies-between-deploys rule, why NATS stream names and schema-like values are code, typed fail-fast config parsing at startup, secrets handling, and config anti-patterns. Use when adding configuration, environment variables, secrets, startup wiring, or when unsure where a value should be defined.
---

# Configuration: env vs code

## The decision rule

One question decides where a value lives:

> **Would two deployments of this exact binary ever legitimately need different values?**

- **Yes** → environment (or mounted secret/config file). It is configuration.
- **No** → code. It is part of the service's *identity*, not its configuration.

Second filter for borderline cases: *if ops set this wrong-but-plausible in prod, does the
service fail loudly — or quietly do something meaningless?* Values whose misconfiguration is
silent (a mistyped stream name consumes nothing, forever) want to be code, where a typo is a
compile error or a review diff.

This is the actual 12-factor definition — config is "everything **likely to vary between
deploys**" — which explicitly *excludes* internal constants. "Everything in env" is a misreading
of 12-factor, and it turns services into puzzles where behavior can't be known by reading the code.

## The table

| Environment (varies between deploys) | Code (the service's identity) |
|---|---|
| `DATABASE_URL`, `NATS_URL` | Stream names, subject hierarchies, durable consumer names |
| Credentials, tokens, TLS material | Retry/backoff policy, `max_deliver`, `ack_wait` |
| Listen port / bind address | Database table names, migrations, constraint names |
| Log level and format (json/pretty) | Error codes, serialization formats and versions |
| Pool sizes, concurrency limits | Domain constants and invariants (max sizes, validation rules) |
| External service base URLs | Wire contracts (DTO shapes), API routes |
| Per-environment feature toggles | Everything two deployments must agree on |

Borderline — timeouts and operational limits: sane default **in code**, env override only where
ops has a demonstrated need to tune without a redeploy, and each override documented on the
Config field. Default posture: no knob.

## Why stream names (and their kin) are code

A stream name, subject hierarchy, consumer durable name or table name is **schema**: publisher
and consumer must agree on it exactly, and the code is written against its retention, ordering
and semantics. Making it env-configurable buys nothing — no two deployments of the same service
legitimately disagree about it — and sells a nasty failure mode: a typo yields a consumer reading
an empty stream with no error, no messages, forever. Renaming a stream is a real change with
migration steps (`incremental-delivery`), not a config edit. Define the contract once:

```rust
/// The service's messaging contract — one module, one source of truth.
pub mod emner {
    pub const STREAM: &str = "GODKJENNINGER";
    pub const INGEST_CONSUMER: &str = "ingest";
    pub fn godkjenning(orgnr: &Organisasjonsnummer) -> String {
        format!("godkjenninger.{}", orgnr.as_str())
    }
}
```

One exception: test or multi-tenant **isolation** via a single explicit prefix, applied in
exactly one place (`format!("{prefix}{}", emner::STREAM)`) and driven by test setup — never a
free-form override of the whole name.

## Typed config, parsed once, fail fast

- One `Config` struct built at startup; that constructor is the **only** place `std::env` is
  read. `env::var` deep in the codebase is a hidden, untestable contract nobody can enumerate.
- Fail fast and *completely*: collect and report **all** missing/invalid variables in one
  startup error — not one new discovery per restart.
- Parse, don't validate (M-STRONG-TYPES): fields are `Url`, `NonZeroU32`, `Duration`, your
  newtypes — never raw `String`s passed onward.
- Defaults live in code; env only overrides. A variable is *required* only when no sane default
  can exist (`DATABASE_URL`).

```rust
#[derive(Debug)]
pub struct Config {
    pub database_url: SecretUrl,     // redacting Debug — see Secrets
    pub nats_url: Url,               // no credentials in the URL — use a creds file
    pub http_port: u16,              // default 8080
    pub db_pool_size: NonZeroU32,    // default 10
    pub log_format: LogFormat,       // enum Json | Pretty — not a String
}
```

## Secrets

- Delivered via env or mounted secret files — never in code, never in git, never as a default.
- Wrapped in redacting types (`secrecy::SecretString`, or your own newtype with redacted
  `Debug` — the same pattern as the `observability` skill). Connection URLs embedding passwords
  count as secrets.
- Because secrets redact at the type level, **log the effective config at startup**:

  ```rust
  tracing::info!(config = ?config, "starting");   // secrets redacted by their types
  ```

  This one line answers half of all "works locally, broken in staging" incidents.

## Anti-patterns

- **Env read at handling time.** Config is startup input. A value that must change at runtime is
  *state*, and lives somewhere with explicit semantics (database, KV bucket) — not in a env var
  someone edits and half-restarts into.
- **Mode flags multiplying.** A growing set of boolean env vars selecting behaviors is the
  config edition of the bolted-on parameter (AGENTS.md fit-analysis): the binary is trying to be
  two services. Discuss the structure instead.
- **Just-in-case knobs.** Every knob is a test-matrix dimension and a future incident at the
  value nobody tested. Add the knob when a second real value exists, not before.
- **Two sources of truth**: a constant in code *and* an env override for the same value. Pick
  the side of the table it belongs on.

## Review checklist

- [ ] Every new env var passes the varies-between-deploys test; everything else is a constant
- [ ] Stream/subject/consumer/table names in code, one module, one source of truth
- [ ] `std::env` only in Config construction; fields typed and validated; all errors reported at once
- [ ] Secrets (incl. URLs with credentials) in redacting types; startup logs effective config
- [ ] No mode-flag accretion, no just-in-case knobs, no value defined in two places
