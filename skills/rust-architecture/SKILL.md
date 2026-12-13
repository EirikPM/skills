---
name: rust-architecture
description: Structure Rust services by business feature, with cohesive operations and ports/adapters inside each feature. Covers dependency direction, pure business rules, DTO boundaries and DB/messaging consistency. Use when placing code, defining feature boundaries, or deciding whether to split a module, type or crate.
---

# Architecture for Rust services

## Features first, boundaries inside

Group code by business capability, such as `søknader/avhorning_storfe`. A change to one feature
should usually be understandable in that feature's directory. Do not create top-level
`domene`, `app` and `infra` folders as a template for every service.

Hexagonal architecture describes dependency boundaries, not a required folder tree. Within a
feature, adapters depend on business-facing contracts; business rules do not depend on drivers.
The responsibilities below may share a module until separating them makes navigation clearer.

| Layer | Contains | May depend on |
|---|---|---|
| **Domain** | Domain types (`Godkjenning`, `Tidsperiode`), invariants, pure decision logic, small typed errors for broken rules | std + small value crates (chrono, thiserror) only — no sqlx, no async-nats, no serde on domain types |
| **Application** | Use cases / orchestration, ports (narrow traits); `anyhow::Result` with context (`rust-error-design`) | domain + anyhow |
| **Infrastructure** | Adapters: sqlx repositories, NATS consumers/publishers, HTTP clients, DTOs | application + domain + the driver crates |
| **Edge** | `main`, config parsing (see `configuration`), wiring, tracing init, the one place that decides what an error means | everything |

Business decisions should be testable without a runtime, database or network. Pure adapter
logic, such as mapping a database row or wire DTO, still belongs with its adapter; being pure
does not make it a domain rule.

Ports are owned by the feature that needs them and implemented by adapters. A port can earn its
place by enforcing that boundary even with one implementation. Keep the contract about the
feature's needs, not SQLx, NATS or HTTP types. For example, one `SøknadRepository` can offer both
`finn` and `lagre`; do not create a separate trait for every method. Use concrete types where
no substitution or dependency boundary is needed (`rust-idiomatic`).

## Cohesive operations

Related operations may share a type when they act on the same business concept and invariants.
For example, `Konto::sett_inn` and `Konto::ta_ut` belong with the account's balance rules.
A feature component such as `Søknadsbehandling` can likewise expose `registrer` and `trekk`
when it coordinates the same application lifecycle. Its name and methods must follow the
project's actual glossary; these are examples, not a required API.

A use-case component can expose several related operations. Give a struct, port, adapter or
error type a concrete responsibility that its callers need. Use functions for stateless work without a meaningful
receiver. Split a component when responsibilities, dependencies or lifecycles diverge, not
because it has several methods; keep unrelated work out of a catch-all manager.

## Functional core, imperative shell

Put decisions in pure functions or domain methods; keep I/O in an orchestration that fetches
inputs, calls the core and executes its decision. Pure-core tests need no I/O mocks:

```rust
// Domain: pure decisions tested independently of I/O
pub enum IngestBeslutning {
    SettInn(NyGodkjenning),
    Oppdater { id: GodkjenningId, endring: Endring },
    Ignorer(IgnorerÅrsak),          // duplicate, out-of-order, expired ...
}

pub fn avgjør_ingest(
    eksisterende: Option<&Godkjenning>,
    innkommende: &GodkjenningKommando,
) -> Result<IngestBeslutning, DomainError> { /* no I/O, no async */ }
```

```rust
// Application: thin imperative shell
let eksisterende = repo.finn(kommando.orgnr()).await?;
match avgjør_ingest(eksisterende.as_ref(), &kommando)? {
    IngestBeslutning::SettInn(ny) => repo.sett_inn(ny).await?,
    IngestBeslutning::Oppdater { id, endring } => repo.oppdater(id, endring).await?,
    IngestBeslutning::Ignorer(årsak) => tracing::info!(årsak = ?årsak, "ignored"),
}
```

If a use case is hard to test, look for business decisions mixed with I/O. Extract those where
useful; keep adapter integration tests and targeted port fakes for the behavior they verify.

## Make invalid states unrepresentable

- Enums over flag combinations: `enum Status { Aktiv, Avsluttet { dato: Dato } }` — not
  `aktiv: bool, avsluttet_dato: Option<Dato>` (which allows `(true, Some(_))`).
- Invariants live in constructors: `Tidsperiode::new(fra, til)` rejects `til < fra`, so no code
  after it ever rechecks (parse, don't validate — M-STRONG-TYPES-GUARD).
- Required-together data travels together: one `Option<Kontakt>` instead of three parallel
  `Option` fields.
- Lifecycle as typestate when transitions matter: `Melding<Mottatt> -> Melding<Validert>` — a
  function that requires `Melding<Validert>` cannot receive an unvalidated one. Use sparingly;
  an enum is often enough.

## DTOs at the boundary, domain types inside

Never `#[derive(Deserialize)]` on a domain type with invariants — deserialization would bypass
the constructor. Wire formats get their own structs in infrastructure, converted via `TryFrom`:

```rust
// Infrastructure: mirrors the wire format exactly, zero invariants
#[derive(Deserialize)]
pub struct GodkjenningDto { pub orgnr: String, pub gyldig_fra: String, /* ... */ }

impl TryFrom<GodkjenningDto> for GodkjenningKommando {
    type Error = UgyldigMelding;   // typed: the consumer terminates these (rust-error-design)
    fn try_from(dto: GodkjenningDto) -> Result<Self, Self::Error> { /* parse each field */ }
}
```

This decouples your domain from wire-format churn, gives mapping failures a typed home (no
string-matching!), and keeps serde out of the domain layer. Same rule for database rows
(`FromRow` structs in the repository, `TryFrom` into domain — see `sqlx-postgres`).

## Consistency across DB and messaging

"Write to Postgres AND publish to NATS" cannot be atomic by hoping. Pick explicitly:

1. **Transactional outbox** (default for must-not-lose events): write the event into an `outbox`
   table in the same transaction as the domain rows; a separate task publishes outbox rows to
   NATS (with `Nats-Msg-Id` = outbox id for dedup) and marks them sent. Delivery is at least once. If per-application ordering matters,
   define the sequence and how the dispatcher preserves it across concurrent work and retries.
2. **Idempotent republish**: if the event is derivable from state, republish on a schedule/rescan
   and rely on consumer idempotency.
3. **Accept loss** — valid for pure telemetry; say so in a comment.

Publishing inside the DB transaction is always wrong (holds the tx across network I/O, and the
publish can succeed while the commit fails).

## Workspace layout

Start with one crate and feature modules. A possible layout for an established feature is:

```text
src/
  søknader/
    mod.rs
    avhorning_storfe/
      mod.rs          # Feature API; keep implementation details private
      søknad.rs       # Domain data and invariants
      behandling.rs   # Related operations and the ports they need
      postgres.rs     # Persistence adapter, when needed
```

This is not a scaffold to generate automatically. Small features can stay in one file; add
files or an adapters directory when they make the feature easier to navigate. Keep shared code
outside a feature only when it has a real shared responsibility. Split crates for a concrete
dependency boundary, reuse or build benefit, preserving feature cohesion.

For Unicode module names loaded from files, Rust requires an explicit `#[path]` attribute:
`#[path = "søknader/mod.rs"] mod søknader;` in `src/lib.rs`, and
`#[path = "søknad.rs"] mod søknad;` in the feature's `mod.rs`. Alternatively use the project's
agreed ASCII spelling for module paths. Follow one convention; Unicode domain types and methods
do not need this workaround. See the [Rust Reference](https://doc.rust-lang.org/reference/identifiers.html#ident.ascii-limitations).

## When NOT to abstract

- No trait without a useful contract, boundary or substitution need; one implementation can suffice.
- No generic parameter without useful variation or a boundary contract to express.
- No "manager"/"service" indirection layers that only forward calls.
- Share repeated logic when its meaning and reasons to change are the same; do not use an
  occurrence count as a substitute for that judgment (`incremental-delivery`).
- Deleting unused generality is a valuable step; propose it when found.

## Review checklist

- [ ] Related code grouped by feature; additional files and crates serve a concrete purpose
- [ ] Dependency direction preserved inside features; domain imports no driver/framework crates
- [ ] Related operations stay cohesive; no automatic struct or trait per use case
- [ ] Decisions in pure functions or domain methods; I/O orchestration easy to follow
- [ ] No `Deserialize`/`FromRow` on invariant-carrying domain types; `TryFrom` at boundaries
- [ ] Illegal states unrepresentable (enums, constructors, together-travelling data)
- [ ] DB+NATS consistency strategy explicit (outbox / idempotent republish / accepted loss)
- [ ] Every abstraction earns its keep; ports express feature needs rather than driver APIs

<!-- rule-files:start -->
## Rule files

Details and examples for specific cases, from the shared rule library (`rust-rules`). Open a
rule only when its case comes up: `../rust-rules/rules/<id>.md`, relative to this skill's
folder (normally `~/.config/opencode/skills/rust-rules/rules/<id>.md`). Where a rule and this
skill disagree, this skill wins. Rule examples are kept short and often `unwrap()` or skip
error context; real code follows `rust-error-design`.

- `proj-lib-main-split` - Keep `main.rs` minimal, logic in `lib.rs`
- `proj-mod-by-feature` - Organize modules by feature, not type
- `proj-flat-small` - Keep small projects flat
- `proj-pub-crate-internal` - Use pub(crate) for internal APIs
- `proj-pub-super-parent` - Use pub(super) for parent-only visibility
- `proj-bin-dir` - Put multiple binaries in src/bin/
- `proj-workspace-large` - Use workspaces for large projects
<!-- rule-files:end -->
