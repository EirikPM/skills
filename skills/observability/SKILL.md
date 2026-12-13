---
name: observability
description: Useful, safe diagnostics - operation context and project-approved identifiers on spans, causes preserved where safe and rendered once at the handling boundary, and deliberate treatment of foreign errors and sensitive values. Use when adding or changing logging, tracing, spans, error logging or error responses.
---

# Observability

A useful diagnostic says **what operation failed, how to find the affected work, and why**.
Keep the context an operator needs, within the project's policy for diagnostic data. A field
is not safe merely because it is called metadata or an ID.

## What to log

| Useful when permitted by project policy | Keep out of diagnostic output |
|---|---|
| Approved record/user IDs, message id, stream sequence, trace id | Secrets: passwords, tokens, API keys, private keys, cookies, URLs with credentials |
| What happened: operation, outcome, counts, sizes, durations, attempt number | Personal content: names, addresses, emails, phone numbers, free text, documents |
| Safe cause chains and operation context | National ID numbers (fødselsnummer, D-nummer) |
| SQLSTATE, known schema/constraint names, approved JSON paths | Whole request/message bodies or unreviewed foreign error messages |
| Approved config keys and values | Anything the project's data classification restricts |

Keep approved IDs: they connect diagnostics to the affected work. Identifiers, dates and
record existence can also reveal personal or sensitive information, so use the project's
documented field choices, access rules and retention. If those choices are missing, resolve
them when adding that logging surface; do not invent an agency-wide allowlist or strip useful
approved fields. Subjects, URLs, map keys and message IDs may embed content.

## Context: on the span and in the error

Two places carry approved identifiers, and together they make the useful line:

- **The span** of the unit of work holds what's known when it starts — message id, stream
  sequence or request id, as permitted. Verify that the production subscriber/exporter includes
  the active span fields on the emitted diagnostic.
- **The error's context** names the record the failing step was working on:
  `failed to save approval {id}` (`rust-error-design`).

The edge opens the span and logs the error *inside* it. In this example the span fields are
approved, and `registrer_godkjenning` returns `anyhow::Error` with safe context and sources:

```rust
#[tracing::instrument(skip_all, fields(melding_id = %msg.id, user.id = %msg.avsender))]
async fn håndter_melding(msg: &Melding) {
    if let Err(err) = registrer_godkjenning(msg).await {
        tracing::error!("failed to handle approval message: {err:#}");
    }
}
```

The line in the log, roughly:

```
ERROR håndter_melding{melding_id=812 user.id=u-4711}: failed to handle approval message: failed to save approval 4f1c…: pool timed out while waiting for an open connection
```

- `skip_all` plus explicit `fields(…)`: you choose what's recorded, so an argument holding
  content never ends up in a span by accident.
- One span per incoming message or request. Add more only where a new unit of work starts or
  where timing matters — not on every function.
- An approved ID learned later can go in error context when it adds useful information. If every line needs
  it, declare the field as `tracing::field::Empty` and fill it with `Span::current().record(…)`.
- Same ID, same field name, everywhere (`godkjenning_id` — not `id` in one place and `approval`
  in another). Log search depends on it; keep the list in the project AGENTS.md.

## Errors: preserve safe causes and render once

- Preserve causes and useful context while propagating errors. Before making an error part of a
  loggable chain, check whether its `Display`, `Debug` or sources can contain restricted values.
  A boundary adapter may retain safe category, location and operation details while deliberately
  omitting a value-bearing foreign source. This is not an accidental loss of diagnostics, and
  does not require a catalog of generic error codes.
- For a safe `anyhow::Error` chain, `{err:#}` renders context and causes together. Do not append
  the same source again. Alternate `Display` is not a universal chain renderer: for other error
  types, inspect their formatting and use the existing safe reporter if traversal is needed.
- `#[instrument(err)]` uses the error's `Display`; it neither guarantees a complete chain nor
  sanitizes it. Choose one reporting path so an explicit handler log does not duplicate it.
- Log inside the unit of work's span, as above, so the error line carries its IDs.
- Layers in between add context (`rust-error-design`); they don't log. One failure, one error line.
- `warn!` = handled, will retry. `error!` = gave up, or a human must act. `info!` = business
  events worth seeing in production, sparingly. `debug!` = developer detail.

## Foreign errors and decoding

Foreign error text is not a safe-data contract. Check the errors used by this boundary, including
their nested sources. Two common cases:

- **JSON decoding** (`serde_json`): errors may repeat input. A small generic boundary can keep
  category and position without keeping the raw error. `from_slice` also checks that the entire
  input is one JSON value, allowing only trailing whitespace:

  ```rust
  #[derive(Debug, thiserror::Error)]
  #[error("invalid JSON ({category:?}) at line {line}, column {column}")]
  pub struct UgyldigMelding {
      category: serde_json::error::Category,
      line: usize,
      column: usize,
  } // Deliberately no raw source: its message may contain input.

  pub fn dekod<T: serde::de::DeserializeOwned>(bytes: &[u8]) -> Result<T, UgyldigMelding> {
      serde_json::from_slice(bytes).map_err(|err| UgyldigMelding {
          category: err.classify(),
          line: err.line(),
          column: err.column(),
      })
  }
  ```

  Add schema-aware paths when they materially help diagnosis. `serde_path_to_error` paths can
  include input-controlled map keys and enum tags; do not log `path().to_string()` blindly.
  Keep known schema fields and mask dynamic segments. With a manually driven deserializer, call
  `de.end()` after deserialization and adapt that error too. See `rust-serde`.

- **Postgres**: `detail()` can contain row values, and `message()` can echo input through casts,
  functions or triggers. Typed parameters help correctness but do not make server error text
  safe. For a value-bearing error, retain SQLSTATE, approved schema/constraint names and operation
  context at the reporting boundary. The original can stay attached internally when all sinks use
  safe rendering. If an integration automatically exports the full chain, adapt it before that point.
  Preserve ordinary safe causes, such as a reviewed pool-timeout error, without additional mapping.

## Redaction at the type boundary

- Secrets: `secrecy::SecretString` — its `Debug` never shows the value. URLs with credentials
  count as secrets (`configuration`).
- Types that hold personal content (`Navn`, `Fødselsnummer`, `Fritekst`): a hand-written `Debug`
  that shows only the type name, and no `Display` — then `%navn` won't even compile in a log
  macro. One leak test per such type:

  ```rust
  impl fmt::Debug for Fødselsnummer {
      fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
          f.write_str("Fødselsnummer(***)")
      }
  }

  #[test]
  fn debug_viser_ikke_fødselsnummeret() {
      let fnr = testdata::fødselsnummer();
      assert!(!format!("{fnr:?}").contains(fnr.as_str()));
  }
  ```

- Derive `Debug` when the fields are safe for its intended uses. Approved IDs do not need
  redaction merely because they arrived in a request. Review nested fields and foreign types;
  a redacting wrapper does not protect code that extracts and logs its raw value.

## Error responses

Follow the existing response contract: a kind when clients use it, a safe user-facing explanation,
and an approved trace id for support. Do not expose internal cause chains. A domain error's
message is suitable only if it contains information this caller may see. Keep internal diagnostic
detail separately; a simple client response is not a reason to flatten the internal error.

## Metrics

Labels stay low-cardinality: operation, outcome, the edge's error kind. IDs never become metric
labels — they belong in logs and traces.

## Review checklist

- [ ] The diagnostic explains the operation, affected work and cause using approved fields
- [ ] Approved identifiers on unit-of-work spans, with the repo's usual field names
- [ ] Useful safe causes preserved and rendered once at the handling boundary
- [ ] No secrets, personal content or national ID numbers in logs, spans, errors, panics or metrics
- [ ] Foreign errors and dynamic paths adapted where needed; whole-input JSON validation retained
- [ ] Redacting types and boundary diagnostics tested with synthetic sensitive values
- [ ] No generic codes replacing useful diagnostics; intentional safe adaptation is documented

<!-- rule-files:start -->
## Rule files

Details and examples for specific cases, from the shared rule library (`rust-rules`). Open a
rule only when its case comes up: `../rust-rules/rules/<id>.md`, relative to this skill's
folder (normally `~/.config/opencode/skills/rust-rules/rules/<id>.md`). Where a rule and this
skill disagree, this skill wins. Rule examples are kept short and often `unwrap()` or skip
error context; real code follows `rust-error-design`.

- `obs-tracing-over-log` - Use `tracing` for structured, span-aware diagnostics instead of `println!` or bare `log`
- `obs-library-facade` - Libraries emit through the tracing/log facade and never install a subscriber
- `obs-structured-fields` - Record structured key-value fields, not values interpolated into the message string
- `obs-instrument-spans` - Use `#[tracing::instrument]` and spans to attach context to async tasks and requests
- `obs-levels-filter` - Use log levels meaningfully and filter with `EnvFilter` / `RUST_LOG`
- `obs-error-chain` - Log errors with their full source chain, and log each error exactly once
- `obs-no-sensitive-data` - Redact or skip secrets and PII before they reach a log; never log them raw
- `obs-log-overhead` - Keep telemetry on hot paths cheap: no allocation per event and no per-item events in inner loops
<!-- rule-files:end -->
