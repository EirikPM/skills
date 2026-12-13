---
name: audit-logging
description: Audit trails - recording who did what to which record, kept separate from diagnostic logs - agreed event semantics, atomic change events, durable denied and failed attempts, read-audit policy and retry deduplication. Use when adding or changing operations that read or change personal data, decisions, permissions or other records that need an audit trail.
---

# Audit logging

Diagnostic logs (`observability`) tell developers what went wrong. An **audit trail** tells
security, compliance and the people the data is about *who did what to which record, and when*.
Different readers, rules and storage — keep them apart.

| | Diagnostic log (`tracing`) | Audit trail |
|---|---|---|
| Read by | Developers, operations | Authorized audit readers under the applicable access policy |
| Content | Approved diagnostic context | An agreed set of fields per event |
| Completeness | According to the diagnostic pipeline's guarantees | Every required event, with an explicit delivery and failure policy |
| Stored in | The log platform, short retention | An append-only store with restricted access and agreed retention |
| Format changes | Preserve consumers such as alerts and dashboards | Agreed with whoever owns the audit requirements |

## Which actions are audited

The project AGENTS.md or linked policy names the audited actions and outcomes — for example
reads, decisions or permission changes — together with the fields, retention, access and failure
policy. Government use alone does not define these requirements. Resolve missing requirements
before implementing an audit-dependent operation. A missing required event is a blocking review
finding; not every diagnostic or operation is automatically an audit event.

## What an event contains

```rust
pub struct AuditEvent {
    pub event_id: Uuid,            // stable across delivery retries; unique in the audit store
    pub at: DateTime<Utc>,         // server time
    pub actor: Actor,              // user or service id, and on whose behalf
    pub action: AuditAction,       // a fixed enum, never free text
    pub target: Target,            // record type + the identifiers this event requires
    pub outcome: Outcome,          // Succeeded, Denied or Failed; define success for each action
    pub trace_id: Option<String>,  // approved correlation with diagnostic logs
}
```

- Keep the actor and target identifiers required to identify the action. They can be sensitive,
  which is why audit access, retention and permitted fields are defined separately from diagnostics.
- Content, no: no field values, no before/after copies. If a requirement explicitly asks for
  them, that's a design decision, not a default.
- Include denied and failed attempts when required. Distinguish an authorization decision, a
  committed change and a data-release attempt; an event must not claim more than the service knows.

## Writing events reliably

- **Successful changes:** insert the committed-change event in the same transaction as the
  change. A rollback must leave neither. If events must reach a central audit system, insert an
  outbox entry in that transaction and deliver it reliably (`rust-architecture`).

  ```rust
  let mut tx = pool.begin().await?;
  godkjenninger.oppdater(&mut tx, &godkjenning).await?;
  audit.record(&mut tx, AuditEvent::changed(&actor, Target::godkjenning(godkjenning.id()))).await?;
  tx.commit().await?;
  ```

- **Denied or failed attempts:** an event required for an unsuccessful attempt must survive the
  business transaction's rollback. Write it through a separate durable transaction or audit sink,
  after ending the failed transaction where applicable. If recording is required before returning
  the result, wait for durable confirmation. A denied read releases no protected data, including
  when the audit write fails. Follow the agreed escalation/availability
  policy if this write also fails, preserving both the original failure and the audit failure.
- **Uncertain commits:** a commit error can leave the outcome unknown. Do not label the change
  definitely failed or retry it blindly. Reconcile using the operation's idempotency key and
  authoritative stored state; use an explicit unknown outcome if the event contract supports it.
- **Reads:** define what is recorded: authorization, access to stored data, or an attempt to
  release it. Recording before a response does not prove the client received it. If durable audit
  is a precondition for release, persist the event before sending any protected data and fail
  closed on audit failure. Otherwise follow the project's explicit availability policy. Define
  the meaning of an event for streaming or partially completed reads too.
- Never write audit events through `tracing`. Log pipelines drop, sample and reformat lines, and
  have the wrong access rules.
- The audit store is append-only for application operations. Retention and any required removal
  are separately controlled; application handlers never rewrite history.

## Retries and duplicate delivery

Use the same `event_id` when retrying delivery of one event, and enforce uniqueness at the
destination. An outbox dispatcher may deliver more than once; that must not produce multiple
logical audit records. Preserve the original event time rather than replacing it on delivery.

For an idempotent mutation, bind its successful audit event to the same logical operation as the
business change. A retry must not manufacture another committed-change event. Distinct access
or denied attempts are separate events when the policy audits attempts; do not collapse them
because actor, action and target match. A trace id alone is not a deduplication key.

## Testing

Test the event semantics, not just whether `record()` was called:

- A committed mutation has one logical event with the required fields; rollback has no successful
  change event, while a required denied/failed-attempt event survives independently.
- Delivery retries deduplicate one event; distinct audited access attempts remain distinct.
- Audit outages and uncertain commit outcomes follow the agreed policy, including whether data
  may be released and how an operator can reconcile the result.

## Review checklist

- [ ] Required actions/outcomes and their meaning come from the project policy
- [ ] Events have a stable event id, time, actor, action, required target IDs and outcome; no content by default
- [ ] Committed-change events are atomic with the change; denied/failed-attempt events survive rollback
- [ ] Read events describe what happened accurately and enforce the agreed release policy
- [ ] Delivery retries deduplicate events without hiding distinct attempts; uncertain commits are reconciled
- [ ] Not written through `tracing`; the audit store is append-only
- [ ] Event format unchanged, or the change agreed
