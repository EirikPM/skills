---
name: nats-jetstream
description: NATS and JetStream in Rust with async-nats - choosing core NATS vs JetStream, stream and consumer design, ack/nak/term semantics, redelivery and poison messages, dedup and idempotency, graceful shutdown, and tracing correlation. Use when writing or refactoring NATS producers, consumers, stream configuration or message handling.
---

# NATS & JetStream (async-nats)

## Core NATS vs JetStream

- **Core NATS** (fire-and-forget pub/sub, request/reply): ephemeral signals, RPC-style queries,
  anything where a missed message is fine.
- **JetStream**: anything that must survive a restart — ingest pipelines, commands, events that
  feed projections. If you would be sad to lose it, it goes in a stream.

## Provisioning is code

Streams and consumers are schema. Declare them idempotently at startup so environments can't
drift, and review changes like migrations:

```rust
let js = async_nats::jetstream::new(client.clone());

let stream = js
    .get_or_create_stream(stream::Config {
        name: "GODKJENNINGER".into(),
        subjects: vec!["godkjenninger.>".into()],
        retention: RetentionPolicy::Limits,
        duplicate_window: Duration::from_secs(120),   // enables publish dedup, see below
        ..Default::default()
    })
    .await?;

let consumer = stream
    .get_or_create_consumer("ingest", consumer::pull::Config {
        durable_name: Some("ingest".into()),
        ack_policy: AckPolicy::Explicit,
        ack_wait: Duration::from_secs(30),   // must exceed worst-case handling time
        max_deliver: 5,                      // bounded redelivery — never unlimited
        ..Default::default()
    })
    .await?;
```

Prefer **durable pull consumers**; push consumers make backpressure and scaling harder.

## The ack decision is the heart of the consumer

The consumer loop is the edge: the one place that decides what a failure means
(`rust-error-design`). Known-permanent failures are terminated; everything else is retried with
backoff — never decided by message text:

```rust
let mut messages = consumer.messages().await?;
while let Some(msg) = messages.try_next().await? {
    let info = msg.info()?;
    let span = tracing::info_span!(
        "handle_message",
        subject = %msg.subject,
        stream_seq = info.stream_sequence,
        delivery = info.delivered,
    );

    let ack = async {
        match håndter(&msg).await {
            // Only after side effects are durably committed (tx committed, event in the outbox)
            Ok(()) => AckKind::Ack,
            Err(err) if is_permanent(&err) => {
                tracing::error!("rejecting message permanently: {err:#}");
                AckKind::Term
            }
            Err(err) => {
                tracing::warn!("message failed, will be redelivered: {err:#}");
                AckKind::Nak(Some(backoff(info.delivered)))
            }
        }
    }
    .instrument(span)
    .await;

    // A failed ack is harmless: the message comes back after ack_wait and is handled idempotently.
    if let Err(err) = msg.ack_with(ack).await {
        tracing::warn!(stream_seq = info.stream_sequence, "failed to ack message: {err}");
    }
}

/// Failures that redelivery can't fix. Everything else is retried; `max_deliver` bounds it.
fn is_permanent(err: &anyhow::Error) -> bool {
    err.chain()
        .any(|cause| cause.is::<UgyldigMelding>() || cause.is::<UgyldigTidsperiode>())
}

fn backoff(delivered: i64) -> Duration {
    Duration::from_secs(2u64.saturating_pow(delivered.min(6) as u32))   // 2s..64s, capped
}
```

Rules of thumb:

- **Ack after** side effects, never before ("at-least-once" means your handler *will* see retries).
- **Term** only what redelivery can't fix — an invalid message, a broken domain rule — and log it
  as `error!` with the full chain. That line is your DLQ ticket.
- **Nak** everything else, with backoff. Retrying a permanent failure a few times is cheap;
  terminating a temporary one loses the message. `max_deliver` bounds the retries, and the
  MAX_DELIVERIES advisory (below) catches what runs out.
- Duplicates aren't failures: the handler's idempotent write reports "already stored" and the
  message is acked (`sqlx-postgres`).
- For critical acks use `msg.double_ack().await` (waits for server confirmation).

## Dead letters

`max_deliver` exhaustion and `Term` both emit advisories. Subscribe a small watcher to
`$JS.EVENT.ADVISORY.CONSUMER.MAX_DELIVERIES.<stream>.<consumer>` and republish the referenced
message (by stream sequence) to a `dlq.>` subject, or alert directly. A DLQ nobody watches is a
`/dev/null` with more YAML — wire the advisory to an alert from day one.

## Publishing: dedup + confirmation

At-least-once starts at the publisher. Set a deterministic `Nats-Msg-Id` (natural key, not a
random UUID) so retried publishes dedupe within the stream's `duplicate_window`, and await the ack:

```rust
let mut headers = async_nats::HeaderMap::new();
headers.insert("Nats-Msg-Id", format!("godkjenning-{orgnr}-{versjon}"));

js.publish_with_headers(subject, headers, payload)
    .await?    // sent
    .await?;   // PubAck: actually persisted in the stream
```

Dedup windows are finite — consumers must still be **idempotent** (upsert on natural key,
`ON CONFLICT DO NOTHING` + treat duplicate as success, or version checks).

## Ordering

Per-subject order is only guaranteed with one in-flight message at a time; concurrent handling
(`for_each_concurrent`) trades order for throughput — make that trade explicitly. For rebuilding
projections, use an ordered (ephemeral) consumer from sequence 1.

## Graceful shutdown

On SIGTERM: stop pulling new messages, finish (or nak) in-flight ones, then drain so pending acks
flush:

```rust
consumer_task.abort_pull();        // however your loop is structured: break it
inflight.join_all().await;
client.drain().await?;             // flushes buffers, closes cleanly
```

Un-acked messages are redelivered after `ack_wait` — shutdown correctness rests on idempotent
handlers, not on heroics.

## Observability

- One span per delivery with `subject`, `stream_seq` and `delivery`, and the ack decision logged
  inside it. Domain IDs (`godkjenning_id`, `orgnr`) arrive through the error context, or are
  recorded on the span once decoded (`observability`). Never log message bodies or personal
  content.
- Propagate trace context across services in headers (`traceparent`), extract on consume.
- Watch consumer health: `num_pending` (lag) and `num_ack_pending` (stuck handlers) from
  `consumer.info()` — export as metrics and alert on growth.

## Review checklist

- [ ] Stream/consumer config declared idempotently in code, `max_deliver` bounded, `ack_wait` > handling time
- [ ] Ack after durable side effects; term only what redelivery can't fix; nak with backoff otherwise
- [ ] Ack decided in one place (`is_permanent`), never by message text
- [ ] MAX_DELIVERIES advisory wired to DLQ/alert
- [ ] Publishes: deterministic `Nats-Msg-Id`, PubAck awaited; consumers idempotent regardless
- [ ] Span per delivery with IDs; no message bodies or personal content in logs; lag metrics exported
