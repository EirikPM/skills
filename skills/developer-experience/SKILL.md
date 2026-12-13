---
name: developer-experience
description: Developer experience for Rust and TypeScript/Next.js projects - fast feedback loops, one-command workflows (justfile), reproducible local environments (Postgres/NATS via compose), .env.example as contract, editor config in the repo, helpful dev-time errors, lightweight ADRs, and CI that mirrors local gates. Use when setting up a project, when feedback loops feel slow, when onboarding is manual, or when reviewing changes that add setup steps, env vars or slow tests.
---

# Developer experience

DX is measured in two numbers: **time from keystroke to feedback** and **time from clean clone
to running system**. Both decay silently — every "quick manual step", undocumented variable and
slow test is DX debt, and it compounds exactly like tech debt. Treat DX regressions as review
findings, not as ambience.

## The feedback ladder

Push every check as far down as it can live — each rung is ~10× faster than the next:

1. **Editor** (ms): type errors, clippy, eslint, format-on-save.
2. **Watch loop** (s): `bacon` / `vitest --watch` / `next dev` running while you work.
3. **`just verify`** (min): the full gates, identical to CI.
4. **CI** (min): the same gates, nothing more — CI should never be the place you *discover*
   a class of error, only where it's enforced.

A check that only exists in CI is a check with a 10-minute feedback loop. A check that only
exists in someone's head is not a check.

## One command per intention (justfile)

Every intention a developer has gets exactly one memorable command; `just` with no args lists
them all. The project-template ships a starter:

```just
setup:        # clean clone → running system, one command
up / down:    # local Postgres + NATS via docker compose
dev-api:      # watch loop for the Rust service (bacon)
dev-web:      # next dev
verify:       # THE gates — byte-identical to CI and AGENTS.md
db-reset:     # wipe + remigrate + seed local database
```

Rules: `just verify` and CI run the *same commands* (drift here means "works locally" and
"passes CI" are different claims). New recurring task → new recipe, in the same change. If the
README says "then run these four commands", that's a recipe that hasn't been written yet.

## Reproducible local environment

- `compose.yaml` with Postgres and NATS (JetStream on), **healthchecks**, and pinned image
  versions — `docker compose up -d --wait` blocks until actually ready, no sleep-and-retry.
- A seed script (`just db-reset`) creating enough realistic data to click around. An empty local
  system is a system nobody tests against.
- Toolchains pinned **in the repo**: `rust-toolchain.toml`, Node via `engines` + `.nvmrc` —
  developers, agents and CI build with identical versions by construction.
- `.env.example` is a **contract**, not a courtesy: every variable the app reads, with a comment
  and a safe local default (see `configuration` — the typed Config and `.env.example` must list
  the same set; agents maintain `.env.example` freely since it holds names and dummies, never
  real values — real `.env` stays unread per AGENTS.md).

## Fast loops, per stack

Rust:

- `bacon` for continuous check/clippy/test in a side terminal; `cargo nextest` for faster,
  better-reported test runs.
- Compile times are architecture (`rust-architecture`): small workspace crates parallelize;
  keeping heavy proc-macro deps out of hot-path crates pays every single build.
- Dev profile: `[profile.dev] debug = "line-tables-only"` cuts link+debuginfo cost with usable
  backtraces; on Linux, a fast linker (mold/lld) is often the single biggest win.

TypeScript/Next.js:

- `next dev` (Turbopack) is the loop; let the editor + eslint do continuous type feedback and
  keep `tsc --noEmit` in `verify`.
- `vitest --watch` once tests exist — millisecond re-runs are what make the test-first habit
  cheap enough to stick.

## Editor config belongs in the repo

`.vscode/extensions.json` (recommended: rust-analyzer, ESLint) and `.vscode/settings.json`
(format on save; `rust-analyzer.check.command: "clippy"` so the editor shows what CI will
reject) are checked in. Editor setup that lives in the repo onboards the next person — and
makes the *editor* rung of the ladder identical for everyone.

## Errors that help are DX

The error-quality rules (`observability`, `configuration`) are also DX rules:

- Config errors list **all** missing variables at once, with the `.env.example` name to copy.
- Connection failures name the target (service, host — safe metadata): "NATS unreachable at
  nats://localhost:4222 — is `just up` running?" beats `ECONNREFUSED`.
- Local logs are pretty and human (`tracing-subscriber` pretty / Next dev overlay); JSON is for
  production. Same events, different clothes.

## Decisions are captured, not remembered

Significant design decisions (the ones that came out of an alternatives discussion) get a
lightweight ADR in `docs/beslutninger/NNN-tittel.md` — one screenful: context, options
considered, decision, consequences. The advisor's alternatives output is 90% of an ADR already;
capturing it costs a minute and saves the archaeology later ("why is retry-policy on the error
type?"). No process beyond the file.

## CI mirrors local

- CI runs `just verify` — nothing else, nothing more.
- Cache dependencies (Rust target/registry, node_modules) so CI time stays under ~10 minutes;
  a slow CI erodes the small-steps rhythm (`incremental-delivery`) faster than anything.
- A flaky test is quarantined (`#[ignore]` + issue) the day it flakes — a suite that cries wolf
  trains everyone to ignore it.

## Review checklist (DX regressions are findings)

- [ ] New manual setup step? → must be a `just` recipe + README line instead
- [ ] New env var? → `.env.example` entry + typed Config + fail-fast message, same change
- [ ] New slow test in the fast suite? → move/mark it; unit suite stays seconds
- [ ] New recurring command sequence? → recipe
- [ ] Significant decision made? → offer an ADR
- [ ] Clean-clone onboarding still `just setup && just up && just dev-*`?
