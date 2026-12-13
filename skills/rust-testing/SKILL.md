---
name: rust-testing
description: Testing strategy for Rust services - what to test at which level, real Postgres/NATS via testcontainers and sqlx::test, property-based and snapshot testing, characterization tests, test quality and mutation testing. Use when writing tests, deciding which level a test belongs at, or reviewing test quality.
---

# Testing Rust services

## The shape: heavy core, real adapters, thin end-to-end

1. **Pure-core unit tests** (the bulk): the domain's decision functions and validated types
   (`rust-architecture`'s functional core). No tokio, no containers, microseconds each. If this
   layer is hard to test, extract a bigger pure core — don't add mocks.
2. **Adapter integration tests** against **real** dependencies: repositories against real
   Postgres, consumers against real NATS (testcontainers or a spawned `nats-server`). The whole
   point of an adapter is its interaction with the real thing — a mocked Postgres cannot tell you
   that your upsert hits a unique violation or that your query no longer matches the schema.
3. **A few end-to-end flows**: message in → row in DB → event out. Smoke, not matrix.

Mocks/fakes live at the **port** level only (DI ladder: an enum-dispatch fake or in-memory impl),
and only where the real dependency is impractical in that test.

## Postgres: `#[sqlx::test]`

```rust
#[sqlx::test]                       // fresh, migrated, isolated database per test
async fn samme_godkjenning_to_ganger_lagres_en_gang(pool: PgPool) {
    let mut conn = pool.acquire().await.unwrap();

    assert_eq!(sett_inn(&mut conn, &en_godkjenning()).await.unwrap(), Lagret::Ny);
    assert_eq!(sett_inn(&mut conn, &en_godkjenning()).await.unwrap(), Lagret::Fantes);  // the real constraint
}
```

Deliberately test the paths that constraints produce — unique violations, FK violations,
not-null — because that is exactly where conflict handling and error context
(`rust-error-design`) tend to rot.

## NATS

Run a real server in tests (testcontainers, or spawn the `nats-server` binary — it starts in
milliseconds). Test the ack discipline, not just the happy path: transient failure → nak →
redelivered → succeeds; poison message → term → *not* redelivered; duplicate `Nats-Msg-Id` →
deduped. These tests are the specification of your delivery semantics.

## Property-based tests (proptest)

For every parse-don't-validate type, let the machine search for counterexamples:

```rust
proptest! {
    #[test]
    fn organisasjonsnummer_roundtrip(s in "[0-9]{9}") {
        if let Ok(orgnr) = Organisasjonsnummer::parse(&s) {
            prop_assert_eq!(orgnr.as_str(), s);          // parse → print is identity
        }
    }
    #[test]
    fn tidsperiode_aldri_baklengs(fra: NaiveDate, til: NaiveDate) {
        if let Ok(p) = Tidsperiode::new(fra, til) {
            prop_assert!(p.fra() <= p.til());            // invariant holds for ALL inputs
        }
    }
}
```

Also strong for decision functions: generate command/state pairs, assert invariants of the
decision (e.g. `Ignorer` is never returned for a genuinely new orgnr).

## Snapshot tests (insta)

For serialized DTOs, rendered responses and other "big value" outputs: `assert_json_snapshot!`
and review the diff on change. Snapshots document the wire contract; a surprising snapshot diff
is an unplanned breaking change caught early.

## Characterization tests

Before refactoring code with thin coverage (`incremental-delivery`): pin current behavior —
including current bugs — with quick tests at the outermost stable seam. They are scaffolding;
delete or promote them when the refactor lands.

## Test quality

- Test **behavior through the public API**, not implementation echo (M-TAUTOLOGICAL-TESTS: a test
  that restates the code's structure verifies nothing and cements refactoring).
- One reason to fail per test; the name states the rule, domain language welcome:
  `fn avviser_tidsperiode_der_til_er_før_fra()`.
- Assert on **behavior**: `matches!` on typed errors, `is_permanent(&err)` or
  `err.chain().any(|c| c.is::<T>())` through `anyhow`. Check message text only when the text is
  the point — e.g. that the context names the record's ID.
- A leak test for each type with a hand-written redacting `Debug` (`observability`).
- No sleeps: paused-time tokio tests (`rust-async`); no ordering dependence between tests.
- Builders/fixtures for test data (`en_godkjenning()`, `en_godkjenning_med(|g| ...)`) so tests
  state only what they care about.

## Coverage is necessary, mutation is honest

Line coverage says code *ran*, not that anything was *checked*. Periodically run
[`cargo-mutants`](https://mutants.rs): it mutates the code and reports mutants your suite fails
to kill — each surviving mutant is a missing assertion or dead code. Use as an audit (weekly/per
milestone), not a gate.

## Speed is a feature

The small-steps loop (`incremental-delivery`) dies if verification is slow. Keep the unit suite
in seconds; use `cargo nextest run` (parallel, better output, per-test timeouts); mark slow
integration tests `#[ignore]` and run them in CI + before deploy-worthy steps.

## Review checklist

- [ ] New domain logic: pure-core tests; new adapter code: tests against the real dependency
- [ ] Constraint/failure paths tested, not just happy paths
- [ ] Parser/invariant types have proptests; wire contracts have snapshots
- [ ] No tautological tests, no message-text assertions unless the text is the point, no sleeps
- [ ] Suite still fast enough to run on every step

<!-- rule-files:start -->
## Rule files

Details and examples for specific cases, from the shared rule library (`rust-rules`). Open a
rule only when its case comes up: `../rust-rules/rules/<id>.md`, relative to this skill's
folder (normally `~/.config/opencode/skills/rust-rules/rules/<id>.md`). Where a rule and this
skill disagree, this skill wins. Rule examples are kept short and often `unwrap()` or skip
error context; real code follows `rust-error-design`.

- `test-cfg-test-module` - Put unit tests in `#[cfg(test)] mod tests { }` within each module
- `test-use-super` - Use `use super::*;` in test modules to access parent module items
- `test-integration-dir` - Put integration tests in the `tests/` directory
- `test-descriptive-names` - Use descriptive test names that explain what is being tested
- `test-arrange-act-assert` - Structure tests with clear Arrange, Act, Assert sections
- `test-proptest-properties` - Use proptest for property-based testing
- `test-fixture-raii` - Use RAII pattern (Drop trait) for automatic test cleanup
- `test-tokio-async` - Use `#[tokio::test]` for async tests
- `test-should-panic` - Use `#[should_panic]` to test that code panics as expected
- `test-loom-concurrency` - Use `loom` to exhaustively test lock-free and concurrent code
- `test-snapshot-testing` - Use snapshot testing (insta) for complex or serialized output
- `test-no-tautological` - Test properties and independently known values, not a restatement of the code under test
- `test-utils-feature-gated` - Put mocks, fake data, and safety-check overrides behind a `test-util` feature
<!-- rule-files:end -->
