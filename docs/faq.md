# FAQ and design notes

Answers to the questions that come up most often, and the reasoning behind the choices that
were not the obvious ones. The README keeps the short version; this page keeps the detail.

## Frequently asked questions

### What happens when a job throws?

The exception is caught at the execution boundary, classified, and the execution is recorded as
`Failed` with the full stack trace logged at Error level. If the failure is transient and retries
remain, the kit retries with backoff. **The host does not stop, the scheduler loop does not stop,
and no other job is affected.** At the next scheduled occurrence, the job runs again.
See [failure-handling.md](failure-handling.md).

### How does the kit resume after a restart?

Your job writes a checkpoint after each fully successful batch. On the next execution — including
the first one after a crash — `context.Checkpoints.GetAsync<T>()` returns exactly that state.
Items that were already processed are additionally protected by their idempotency records, so a
partially-processed batch replays without duplicating side effects.
See [checkpoints.md](checkpoints.md).

### Why do I need idempotency if I have checkpoints?

Because there is no distributed transaction between "call the external API" and "record that we
called it". A crash in that gap means the item comes back. The checkpoint tells you *where* to
resume; the idempotency record tells you *which items in that range are already done*.
See [idempotency.md](idempotency.md).

### How is the 31st handled in February?

Explicitly, by your choice: `SkipMonth` (no run in short months),
`RunOnLastAvailableDay` (runs Feb 28, or Feb 29 in leap years), or `FailConfiguration` (the
ambiguity is rejected at startup so nobody discovers it in production).
See [monthly-scheduling.md](monthly-scheduling.md).

### What if the host was down when a job was due?

The misfire policy decides: `Skip` (wait for the next occurrence — the default for calendar
schedules), `RunImmediatelyOnce` (run the missed occurrence once, restart-safe),
`RunIfWithinTolerance` (only if it is not too late), or `RescheduleFromNow` (interval/fixed-delay
only). A missed occurrence is never created twice, even if the host restarts repeatedly.
See [scheduling.md](scheduling.md).

### What is the difference between `WithRetry` and `RetryLater`?

`WithRetry` retries *inside* one execution: seconds, in memory, lost if the process restarts.
`RetryLater` queues a *new* execution in a durable store, executed under a revocable lease — a
redeploy during the waiting window does not lose it, and a crash *mid-execution* re-delivers it
once the lease expires. See
[failure-handling.md](failure-handling.md#retry-now-vs-retry-later).

### Can I swap the persistence provider?

Yes. The stores are interfaces (`IJobCheckpointStore`, `IJobExecutionStore`, `IIdempotencyStore`,
`IDeadLetterStore`, `IPendingOccurrenceStore`) plus `IJobLockProvider` for locking. Register your
own implementations instead of calling `UseEntityFrameworkCore`. See
[persistence.md](persistence.md) and [public-api.md](public-api.md).

### How is this different from Hangfire or Quartz?

| | ResilientWorkerKit | Hangfire | Quartz.NET |
|---|---|---|---|
| Primary model | Scheduled jobs you write as classes in your host | Enqueued background jobs with a dashboard | Full scheduler platform |
| Checkpoint/resume | Built in, first-class | Not a concept | Not a concept |
| Idempotency store | Built in | Not a concept | Not a concept |
| Dashboard | No | Yes | Third-party |
| Clustering | No (single active instance) | Yes | Yes |
| Footprint | Small library | Larger platform | Larger platform |

Use Hangfire when you need a dashboard and enqueued fire-and-forget jobs. Use Quartz when you need
clustering and a full scheduler platform. Use ResilientWorkerKit when you already have a Worker
Service, your jobs are polling/sync/reconciliation loops, and what is missing is the reliability
plumbing. See [scope.md](scope.md).

## Design notes

**At-least-once instead of a bigger promise.** Exactly-once across an external API call and a
local database needs both sides in one protocol. Rather than pretend, the kit states the real
contract and ships the two primitives that make it safe in practice — checkpoints and an atomic
idempotency gate. See [execution-semantics.md](execution-semantics.md).

**One hosted service with a loop per job, not one `BackgroundService` per job.** A single owner
makes graceful shutdown, startup recovery and host-wide invariants tractable, while each job
still gets an independent async loop. The isolation guarantee is enforced at two boundaries
(runner and loop), so it holds even if one of them has a bug. See
[architecture.md](architecture.md).

**Occurrence identity instead of "did we run recently?".** A monthly job carries the identity
`monthly-billing:2026-08`. Duplicate suppression asks whether that identity *completed*; misfire
recovery asks whether *any record exists*. That asymmetry is deliberate: the first prevents
double-billing, the second prevents a restart loop from re-creating the same missed run.

**`TimeProvider` everywhere, no `DateTime.Now`.** Schedules are pure functions of their inputs,
so DST gaps, ambiguous fall-back hours, leap years and 31st-of-February cases are ordinary table
tests. A year of scheduling is verified in milliseconds.

**Metrics via BCL primitives, no OpenTelemetry package.** `Meter` and `ActivitySource` are already
the integration point. An adapter package would add a dependency and a version matrix without
solving a real problem. See [observability.md](observability.md).

**The failure classifier defaults unknown exceptions to transient.** An unnecessary retry costs a
few attempts; skipping a necessary one loses work. Deterministic failures are expected to say so
via `PermanentJobException` — the type system carries the intent instead of a heuristic guessing
it.

**Documentation written against the source.** A documentation pass done against the code, not
from memory, found nine real defects — including exception messages being persisted unmasked,
`MaxDelay` not actually being a maximum once jitter was applied, and a health rule that could
never fire for a job that had never succeeded. They are fixed.

**Tests that prove behaviour, not just coverage.** 1.1.0 shipped `RetryLater` with a defect its
own tests could not see: they used a job that threw synchronously over a provider whose async API
completes synchronously, so the scheduler never had to notice the queued follow-up. The suite now
has a yielding-store decorator and job bodies that await. Details in the
[1.1.1 changelog entry](../CHANGELOG.md#111--2026-08-02) and [testing.md](testing.md).

The numbered, dated decisions behind the 2.0.0 release live in
[decision-log.md](decision-log.md).
