---
name: rust-async
description: Async Rust with Tokio - cancellation safety, structured concurrency, graceful shutdown, channels and backpressure, timeouts, and blocking work. Use when writing or reviewing async code, tokio::spawn / select! / JoinSet usage, shutdown paths, channels or long-running tasks.
---

# Async Rust (Tokio)

## Cancellation safety — the silent bug class

Every `.await` is a point where the future can be **dropped**: `select!` drops the losing branch,
timeouts drop the inner future, shutdown drops tasks. A future that has taken a value out of a
channel/socket and not yet acted on it loses that value when dropped.

- Know your primitives: `mpsc::Receiver::recv` is cancel-safe (a lost wakeup loses nothing);
  `read_exact` is not (partial read is discarded). Check docs for the *cancel safety* section
  before using anything in `select!`.
- Pattern: keep state **outside** the future being raced. Take the message in a cancel-safe way,
  then process it *outside* `select!`:

  ```rust
  loop {
      tokio::select! {
          _ = shutdown.cancelled() => break,
          maybe = messages.try_next() => match maybe? {
              Some(msg) => handle(msg).await,   // not racing shutdown mid-handling
              None => break,
          },
      }
  }
  ```

- If handling itself must be interruptible, make the persistence step atomic/idempotent so a
  dropped handler is a retry, not a loss (ties into NATS ack-after-side-effects).

## Structured concurrency

- `JoinSet` over fire-and-forget `tokio::spawn`: tasks have an owner, errors and panics are
  observed on `join_next()`, nothing outlives its parent silently.
- Every spawned task answers: who joins me, how do I shut down, where do my errors go? A spawn
  without all three answers is a leak.
- Panics in tasks must not vanish: check `JoinError::is_panic()` and log/crash deliberately.

## Graceful shutdown — one skeleton, everywhere

```rust
let shutdown = CancellationToken::new();
let mut tasks = JoinSet::new();
tasks.spawn(consumer_loop(js.clone(), shutdown.clone()));
tasks.spawn(outbox_publisher(pool.clone(), shutdown.clone()));

wait_for_sigterm_or_ctrl_c().await;                 // tokio::signal
shutdown.cancel();                                   // 1. tell everyone

let drain = async { while tasks.join_next().await.is_some() {} };
if tokio::time::timeout(Duration::from_secs(20), drain).await.is_err() {
    tracing::warn!("shutdown timeout, aborting remaining tasks");   // 2. bounded patience
    tasks.abort_all();
}
nats_client.drain().await?;                          // 3. flush acks/publishes
```

Loops check `shutdown.cancelled()` in their `select!`; in-flight work finishes or naks. Shutdown
correctness rests on idempotent handlers, not on never being interrupted.

## Timeouts at every edge

No unbounded await on another system, ever: `tokio::time::timeout` (or the client's own
configured timeout) on every HTTP call, DB acquisition, publish and request. A missing timeout is
a hung task that consumes a pool slot forever and stalls shutdown. A timeout is an
ordinary error with context — `.with_context(|| format!("timed out fetching owner for org {orgnr}"))`
— and the edge retries it like any other non-permanent failure (`rust-error-design`).

## Channels and backpressure

- `mpsc::channel(n)` — **bounded, always**. An unbounded channel is an OOM with extra steps; if
  you truly want unbounded, write the comment justifying it.
- `oneshot` for replies, `watch` for latest-value state (config, health), `broadcast` rarely.
- Bounded send that would block = backpressure working. Decide explicitly: wait (default), or
  `try_send` + shed load with a metric.
- Concurrency limits on fan-out: `Semaphore` or `buffer_unordered(n)` — never unbounded
  `for_each_concurrent`.

## Blocking and the runtime

- CPU-heavy or sync-I/O work goes in `spawn_blocking` (or rayon for real compute). Watch for
  hidden blockers: large serde (de)serialization, compression, sync file I/O, DNS via `std`.
- Never `std::thread::sleep`, sync `reqwest::blocking`, or diesel-style sync DB calls on the
  runtime.
- Don't hold a `std::sync::Mutex` guard across `.await` (clippy: `await_holding_lock`). Short
  critical section + `std` mutex is fine; `tokio::sync::Mutex` only when the lock must span an
  await — and then ask if a channel/actor owns the state better.
- Locks in struct fields: prefer `Arc<Inner>` with interior channels/watch over
  `Arc<Mutex<BigState>>` (see M-SERVICES-CLONE, M-AVOID-WRAPPERS).

## Testing async code

- `#[tokio::test(start_paused = true)]` + `tokio::time::advance` — test timeouts, backoff and
  schedules instantly and deterministically. Real-sleep tests are flaky by construction.
- Test shutdown: start the component, cancel the token, assert it drains within a bounded time
  and side effects are consistent.
- Race-prone logic: extract to a pure core (`rust-architecture`) so concurrency is only in the
  thin shell.

## Review checklist

- [ ] Everything inside `select!` verified cancel-safe; processing happens outside the race
- [ ] Tasks owned by a `JoinSet`; errors and panics observed; no orphan spawns
- [ ] One shutdown skeleton: token → bounded drain → abort → NATS drain
- [ ] Timeout on every external await; bounded channels; explicit concurrency limits
- [ ] No blocking on the runtime; no lock guards held across await
- [ ] Time-dependent tests run with paused time

<!-- rule-files:start -->
## Rule files

Details and examples for specific cases, from the shared rule library (`rust-rules`). Open a
rule only when its case comes up: `../rust-rules/rules/<id>.md`, relative to this skill's
folder (normally `~/.config/opencode/skills/rust-rules/rules/<id>.md`). Where a rule and this
skill disagree, this skill wins. Rule examples are kept short and often `unwrap()` or skip
error context; real code follows `rust-error-design`.

**Async/Await**

- `async-tokio-runtime` - Configure Tokio runtime appropriately for your workload
- `async-no-lock-await` - Release `Mutex`/`RwLock` guards before `.await`: take what you need, drop the lock, do the async work, then lock briefly to write back
- `async-spawn-blocking` - Use `spawn_blocking` for CPU-intensive work
- `async-tokio-fs` - Use `tokio::fs` instead of `std::fs` in async code
- `async-cancellation-token` - Use `CancellationToken` for graceful shutdown and task cancellation
- `async-join-parallel` - Use `join!` or `try_join!` for concurrent independent futures
- `async-try-join` - Use `try_join!` for concurrent fallible operations with early return on error
- `async-select-racing` - Use `select!` to race futures and handle the first to complete
- `async-bounded-channel` - Use bounded channels to apply backpressure and prevent unbounded memory growth
- `async-mpsc-queue` - Use `mpsc` channels for async message queues between tasks
- `async-broadcast-pubsub` - Use `broadcast` channel for pub/sub where all subscribers receive all messages
- `async-watch-latest` - Use `watch` channel for sharing the latest value with multiple observers
- `async-oneshot-response` - Use `oneshot` channel for request-response patterns
- `async-joinset-structured` - Use `JoinSet` for managing dynamic collections of spawned tasks
- `async-clone-before-await` - Clone the `Arc` handle, not its contents, before moving it into a spawned task; keep owned handles across `.await` and borrow after it
- `async-fn-in-trait` - Use native `async fn` in traits (stable 1.75) instead of the `async_trait` macro
- `async-async-fn-bounds` - Use `AsyncFn`/`AsyncFnMut`/`AsyncFnOnce` bounds instead of `F: Fn() -> Fut, Fut: Future`
- `async-cancel-safety` - Ensure futures used in `tokio::select!` branches are cancellation-safe
- `async-future-size` - Track the size of futures on hot paths and keep large values out of their state machines
- `async-yield-points` - Add `yield_now().await` points to long CPU-bound loops in async code so they do not starve other tasks

**Concurrency**

- `conc-rayon-par-iter` - Use rayon's `par_iter()` for CPU-bound data parallelism
- `conc-scoped-threads` - Use `std::thread::scope` to borrow stack data across threads
- `conc-atomic-ordering` - Use the weakest correct memory `Ordering` for every atomic operation
- `conc-thread-local` - Prefer `thread_local!` with `Cell`/`RefCell` over `static mut`
<!-- rule-files:end -->
