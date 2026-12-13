---
name: sqlx-postgres
description: Postgres with sqlx - migration discipline, compile-time checked queries, transaction boundaries, error mapping, idempotent writes, pool configuration and row-to-domain conversion. Use when writing or reviewing database code, repositories, migrations or queries.
---

# Postgres with sqlx

## Migrations

- Forward-only, never edit an applied migration. Small migrations, one concern each.
- Every migration must be deployable **while the previous code version is still running** —
  schema changes follow expand → migrate → contract (`incremental-delivery`): add nullable
  column / new table first, backfill, switch code, then tighten constraints and drop the old.
- Constraints are domain rules the database enforces for free: `NOT NULL`, `UNIQUE`, `CHECK`,
  FKs. A named unique constraint is also your idempotency hook and your error-mapping hook —
  name constraints deliberately (`godkjenning_orgnr_versjon_key`).

## Queries: checked at compile time

- `sqlx::query!` / `query_as!` for everything static — schema drift becomes a compile error.
  Run `cargo sqlx prepare --check` in CI (offline mode) so builds don't need a database.
- Dynamic SQL only via `QueryBuilder` with **bound parameters**. String-interpolating a value
  into SQL is an injection bug even when "it's just an internal id".
- One query that does the work beats N queries + app-side assembly: prefer `RETURNING`,
  CTEs and `ON CONFLICT` over read-modify-write round trips (which are also race conditions).

## Transactions

- The **use case** owns the transaction boundary; repositories take `&mut PgConnection` /
  `impl PgExecutor` so they compose inside or outside a tx.
- Keep transactions short. **Never await another system inside a transaction** (HTTP, NATS,
  sleeps) — it holds a pool connection hostage and invites deadlocks/timeouts. Need
  "DB write + publish" to be consistent? Transactional outbox (`rust-architecture`).
- `tx.commit().await?` — and remember the drop-is-rollback semantics are your friend on error
  paths: early `?` returns roll back cleanly.

## Idempotent writes

At-least-once delivery (NATS) means every write path will be retried eventually. Key writes on a
natural key and make redelivery a no-op:

```rust
/// Inserts the approval unless this version is already stored — redelivery is normal.
pub async fn sett_inn(tx: &mut PgConnection, g: &Godkjenning) -> anyhow::Result<Lagret> {
    let ny_id = sqlx::query_scalar!(
        r#"INSERT INTO godkjenning (orgnr, versjon, gyldig_fra, gyldig_til)
           VALUES ($1, $2, $3, $4)
           ON CONFLICT ON CONSTRAINT godkjenning_orgnr_versjon_key DO NOTHING
           RETURNING id"#,
        g.orgnr().as_str(), g.versjon(), g.fra(), g.til(),
    )
    .fetch_optional(&mut *tx)
    .await
    .with_context(|| format!("failed to save approval for org {} version {}", g.orgnr(), g.versjon()))?;

    Ok(if ny_id.is_some() { Lagret::Ny } else { Lagret::Fantes })   // Fantes: ack as normal
}
```

Use `ON CONFLICT ... DO UPDATE` with a version/updated-at guard for upserts that must not
resurrect stale data (`WHERE excluded.versjon > godkjenning.versjon`).

## Errors — context, and the expected cases as values

- Every repository call gets context with the ID:
  `.with_context(|| format!("failed to load approval {id}"))` (`rust-error-design`).
- Expected outcomes are values, decided here where the structure is known: conflicts through
  `ON CONFLICT` (above), missing rows through `fetch_optional` → `None`.
- When a caller really must know that a specific constraint was hit, and `ON CONFLICT` can't
  express it, check it right at the call — by constraint name or SQLSTATE, never by message text:

  ```rust
  match sqlx::query!(…).execute(&mut *tx).await {
      Ok(_) => Ok(Lagret::Ny),
      Err(sqlx::Error::Database(db)) if db.constraint() == Some("godkjenning_orgnr_versjon_key") => {
          Ok(Lagret::Fantes)
      }
      Err(err) => Err(err).with_context(|| format!("failed to save approval {id}")),
  }
  ```

- Never log `PgDatabaseError::detail()` — it contains row values (`observability`).

## Rows vs domain types

`#[derive(FromRow)]` on a row struct in the repository, then `TryFrom<Row>` into the domain type
so constructors enforce invariants (`rust-architecture`). A `FromRow` directly on a domain type
is the same invariant-bypass as `Deserialize` on it. A failed row→domain conversion gets context
(`"approval {id} in the database breaks a domain rule"`) — it means DB constraints and domain
rules have drifted; that's a finding, not an `unwrap`.

## Pool configuration

- `max_connections`: modest (per-instance count × instances < Postgres `max_connections`, leave
  headroom for migrations/ops). More is rarely faster — Postgres does not love 500 connections.
- Set `acquire_timeout` (pool-wait is your first congestion signal — alert on it) and a
  `statement_timeout` (via `after_connect` or role config) so no query can hang forever.
- Separate concerns under contention: a small dedicated pool for background jobs keeps the
  request/consumer path from starving.

## Testing

`#[sqlx::test]` per-test isolated migrated databases; deliberately provoke each named constraint
and assert the value it turns into (`Lagret::Fantes`) or the context on the error (`rust-testing`). Keep a test that runs plain
`cargo sqlx prepare --check` honesty: query cache in sync with migrations.

## Review checklist

- [ ] Migrations forward-only, compatible with running code, constraints named
- [ ] `query!` macros / bound params only; `prepare --check` in CI
- [ ] Tx boundary at use case; nothing external awaited inside a tx
- [ ] Write paths idempotent under redelivery (`ON CONFLICT` + natural key)
- [ ] Repository errors carry context with the ID; conflicts and missing rows are values; `detail()` never logged
- [ ] Row structs separate from domain types; conversions via `TryFrom`
- [ ] Pool bounded and observable (acquire timeout, statement timeout)
