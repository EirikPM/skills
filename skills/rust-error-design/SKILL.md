---
name: rust-error-design
description: Design and review fallible Rust service code. Preserve causes and operation context, use typed outcomes when callers act differently, and decide how to respond at the boundary that understands the failure.
---

# Error handling

Start with the caller. A failed database query usually needs `?` and context. A missing row may
be an ordinary `Option`. Invalid input may need a response the caller can act on. Keep these
distinctions visible in the function that knows what happened.

## Keep the cause and name the operation

In services using `anyhow`, add `Context` where it tells the operator something new. Follow an
existing service's error conventions when they already carry this information. Use a stable
operation and identifiers that the project's data classification permits.

```rust
use anyhow::Context;

pub async fn hent(&self, id: SøknadId) -> anyhow::Result<Option<Søknad>> {
    let rad = sqlx::query_as!(SøknadRad, "SELECT id, fra, til FROM soknad WHERE id = $1", id.0)
        .fetch_optional(&self.pool)
        .await
        .context("failed to load application")?;

    rad.map(Søknad::try_from)
        .transpose()
        .context("stored application violates a domain rule")
}
```

Here `None` means the query succeeded and found no row. The query and conversion both retain
their original error. A caller with nothing to add can simply use `?`.

A duplicate delivery can also be a successful value. When the idempotency key identifies a
previously committed operation, return the existing outcome or success. A colliding key with
different semantics needs the behavior the application contract specifies.

## Give callers the distinctions they use

Use a small typed error when a caller can take a different action, or when a library needs to
document a stable failure contract. A domain constructor can return `UgyldigTidsperiode`.
Keep that type independent of HTTP and NATS. A single error type with a descriptive display
message is enough if callers handle all its cases alike.

With `thiserror`, use `#[source]` for the original cause and `#[from]` when conversion needs
no extra information. Describe the failed operation in the wrapper's display text. Formatting
the source in both the wrapper and the chain repeats it. Preserve a foreign error as an error
object when adding context. Converting it to a string loses its source and type.

## Decide where the origin is known

Decode and validate incoming data at the transport boundary. Then call the service with the
validated value. This lets the reader follow the input failure and the service failure in order.

| Where the failure originated | What the caller can do |
|---|---|
| The submitted application has a reversed period | Return a documented validation response or terminate an invalid message, according to the transport contract. |
| A stored application has the same reversed period | Treat it as a service/data integrity failure. Preserve the failed operation and the violated rule for investigation. |
| A query times out or commit confirmation is lost | Return a service failure. A consumer can retry with backoff and a delivery limit when the operation is idempotent. |

The constructor may produce exactly the same error in the first two cases. Make the decision at
the input call site. Searching the cause chain for that type, or searching display text, loses
the distinction. See `nats-jetstream` for one consumer loop that uses both stages. In HTTP,
keep the established public response contract, including any required public codes. A public
code belongs at that boundary. There is no need for a code method or retry table on every error.

## Emit one diagnostic at the edge

Keep the original cause for investigation. Choose what to emit according to the sources and
the destination. A complete chain (`{err:#}` with `anyhow`) works when **every** display in
that chain is suitable for that log. JSON parsers, PostgreSQL, URLs and upstream bodies can
echo input. Wrapping them with safe context does not change what chain formatting prints.

For a source that can echo input, use the service's existing reporting boundary. For example,
this consumer uses reviewed string literals for its operation contexts. Its period error's
display contains only the rule that failed. Those two properties let it report a useful
reason even when the project permits no identifiers in the log.

```rust
fn report_delivery_failure(err: &anyhow::Error) {
    let operation = err.downcast_ref::<&'static str>().copied();
    let db = err.downcast_ref::<sqlx::Error>();
    let sqlstate = db
        .and_then(sqlx::Error::as_database_error)
        .and_then(|db| db.code());
    let timeout = matches!(db, Some(sqlx::Error::PoolTimedOut))
        .then_some("pool acquisition timed out");
    let rule = err.downcast_ref::<UgyldigTidsperiode>()
        .map(tracing::field::display);

    tracing::warn!(
        operation = operation,
        sqlstate = sqlstate.as_deref(),
        reason = timeout,
        stored_rule = rule,
        "requesting application redelivery"
    );
}
```

The query and conversion in `hent` use `anyhow::Context` directly on their original errors.
That lets the reporter recover the typed source through those contexts. An unfamiliar source
contributes no fields. The event still identifies the failed delivery and omits raw foreign
text. Keep this rendering local to the consumer or its existing reporter. The decision to
retry was already made from where the failure occurred. [Anyhow context and downcasting](https://docs.rs/anyhow/latest/anyhow/trait.Context.html#effect-on-downcasting)

Where permitted, correlation belongs on the request or delivery span. Apply the same field
policy to instrumentation, debug formatting and public responses.

## Tests and refactoring

- Exercise invalid input and an invalid stored row with the same domain violation. Assert the
  two observable outcomes. Also check redelivery after a successful commit.
- Capture the edge event with synthetic data. A pool timeout should identify pool acquisition,
  a constraint failure should retain its SQLSTATE, and a corrupt stored period should name the
  rule. Run these with no approved identifiers. Include a distinctive private marker in a
  foreign error and verify that the sink omits it.
- In existing services, switch one caller at a time. Preserve public responses and retry
  behavior. Remove an unused error mapping after its callers have moved.
- Use `Result` for invalid input and unavailable dependencies. Reserve production `expect`
  for a locally provable invariant and explain it there. Tests may `unwrap()`.

<!-- rule-files:start -->
## Rule files

Details and examples for specific cases, from the shared rule library (`rust-rules`). Open a
rule only when its case comes up: `../rust-rules/rules/<id>.md`, relative to this skill's
folder (normally `~/.config/opencode/skills/rust-rules/rules/<id>.md`). Where a rule and this
skill disagree, this skill wins. Rule examples are kept short and often `unwrap()` or skip
error context; real code follows `rust-error-design`.

**Error Handling**

- `err-anyhow-app` - Use `anyhow` for application error handling
- `err-context-chain` - Add context with `.context()` or `.with_context()`
- `err-no-unwrap-prod` - Propagate errors with `?` or `expect` a documented invariant; keep `unwrap()` out of production paths
- `err-expect-bugs-only` - Reserve `expect()` for violated invariants that indicate bugs; return `Result` for user input, I/O, network, and database failures
- `err-source-chain` - Preserve error chains with `#[source]` or `source()` method

**Anti-patterns**

- `anti-empty-catch` - Handle, propagate, or log every error; make an intentional discard explicit and commented
<!-- rule-files:end -->
