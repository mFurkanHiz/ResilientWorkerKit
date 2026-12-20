# ResilientWorkerKit

A small reliability layer for .NET background jobs: scheduling, retries, checkpoints,
idempotency, failure isolation and health checks for jobs hosted in the .NET Generic Host.

[![CI](https://github.com/mFurkanHiz/ResilientWorkerKit/actions/workflows/ci.yml/badge.svg)](https://github.com/mFurkanHiz/ResilientWorkerKit/actions/workflows/ci.yml)
[![NuGet](https://img.shields.io/nuget/v/ResilientWorkerKit)](https://www.nuget.org/packages/ResilientWorkerKit)
[![.NET](https://img.shields.io/badge/.NET-10.0%20%7C%208.0-512BD4)](https://dotnet.microsoft.com/download/dotnet/10.0)
[![Coverage](https://img.shields.io/badge/coverage-~86%25%20lines-brightgreen)](https://github.com/mFurkanHiz/ResilientWorkerKit/blob/main/docs/testing.md#coverage)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/mFurkanHiz/ResilientWorkerKit/blob/main/LICENSE)

## What it does

A hand-written `BackgroundService` loop usually works until the first unhandled exception stops
the host, a crash mid-batch forces a full reprocess, or a retry sends the same email twice.
ResilientWorkerKit keeps the job itself a plain class with one method, and takes over the parts
that tend to be rewritten in every project: the loop, the schedule, the failure boundary, the
retry policy, durable progress and execution history.

- **Failure isolation** — a job exception never reaches the host or the other jobs; it is
  classified, recorded and logged with its stack trace.
- **Scheduling** — interval, fixed delay, cron, daily, weekly, monthly, last day of month,
  one-time, explicit planned times and run-on-startup, each with its own time zone, timeout,
  misfire and overlap policy.
- **Retries** — exponential backoff with jitter and transient/permanent classification
  (`WithRetry`), plus durable follow-up retries that survive a restart (`RetryLater`).
- **Checkpoints** — save progress after each batch; the next execution resumes from there.
- **Idempotency** — an atomic, database-arbitrated gate so a replayed item does not repeat its
  side effect.
- **Persistence** — in-memory stores by default; EF Core stores (SQLite, SQL Server and other
  relational providers) for state that must survive a restart.
- **Observability** — structured logs with correlation scopes, `System.Diagnostics.Metrics`
  metrics, `ActivitySource` traces and per-job health checks with stuck-job detection.
- **Graceful shutdown** — running jobs receive the cancellation token and a configurable grace
  period; an execution stopped this way is recorded as cancelled, not as successful.
- **HTTP clients** — typed `HttpClient` registration with retry, `Retry-After`, circuit breaker,
  timeouts, correlation and idempotency-key headers, and logging that never records secrets.

The execution contract is **at-least-once execution + durable checkpoints + idempotent
processing**. Exactly-once is not claimed; see
[execution semantics](https://github.com/mFurkanHiz/ResilientWorkerKit/blob/main/docs/execution-semantics.md).

## Install

```bash
dotnet add package ResilientWorkerKit
```

Add the optional packages as needed:

```bash
dotnet add package ResilientWorkerKit.EntityFrameworkCore
dotnet add package ResilientWorkerKit.HealthChecks
dotnet add package ResilientWorkerKit.Http
```

| Package | Use it for |
|---|---|
| [![ResilientWorkerKit](https://img.shields.io/nuget/v/ResilientWorkerKit?label=ResilientWorkerKit)](https://www.nuget.org/packages/ResilientWorkerKit) | The engine: job registration, scheduling, retries, in-memory stores. Start here. |
| [![ResilientWorkerKit.Abstractions](https://img.shields.io/nuget/v/ResilientWorkerKit.Abstractions?label=ResilientWorkerKit.Abstractions)](https://www.nuget.org/packages/ResilientWorkerKit.Abstractions) | Contracts only (`IWorkerJob`, store interfaces). Comes with the engine; reference it directly from projects that implement jobs or stores without depending on the engine. |
| [![ResilientWorkerKit.EntityFrameworkCore](https://img.shields.io/nuget/v/ResilientWorkerKit.EntityFrameworkCore?label=ResilientWorkerKit.EntityFrameworkCore)](https://www.nuget.org/packages/ResilientWorkerKit.EntityFrameworkCore) | Durable execution history, checkpoints, idempotency records, dead letters and the `RetryLater` queue. |
| [![ResilientWorkerKit.HealthChecks](https://img.shields.io/nuget/v/ResilientWorkerKit.HealthChecks?label=ResilientWorkerKit.HealthChecks)](https://www.nuget.org/packages/ResilientWorkerKit.HealthChecks) | Per-job health in the standard ASP.NET Core health-check pipeline. |
| [![ResilientWorkerKit.Http](https://img.shields.io/nuget/v/ResilientWorkerKit.Http?label=ResilientWorkerKit.Http)](https://www.nuget.org/packages/ResilientWorkerKit.Http) | Resilient typed `HttpClient`s for jobs that call external APIs. |

All five packages are versioned and released together.

## Quick start

A job is a class implementing `IWorkerJob`. It is resolved from a fresh DI scope for every
execution, so constructor injection works as usual.

```csharp
using ResilientWorkerKit;

public sealed class CleanupJob(ILogger<CleanupJob> logger) : IWorkerJob
{
    public async Task ExecuteAsync(JobExecutionContext context, CancellationToken cancellationToken)
    {
        logger.LogInformation("Cleanup started (attempt {Attempt})", context.AttemptNumber);
        await Task.Delay(TimeSpan.FromSeconds(1), cancellationToken); // your work here
    }
}
```

Register it in a Worker Service (`dotnet new worker`):

```csharp
using ResilientWorkerKit;

var builder = Host.CreateApplicationBuilder(args);

builder.Services.AddResilientWorkerKit(kit =>
{
    kit.AddJob<CleanupJob>("cleanup", job => job
        .WithInterval(TimeSpan.FromMinutes(10))
        .WithTimeout(TimeSpan.FromMinutes(2))
        .WithRetryCount(3));
});

await builder.Build().RunAsync();
```

That is the whole setup. In-memory stores are registered by default; add
`kit.UseEntityFrameworkCore(...)` when state has to survive a restart.

## Usage

### Schedules

Each job has its own independent loop, so a failing job does not delay the others.

```csharp
builder.Services.AddResilientWorkerKit(kit =>
{
    kit.AddJob<ReservationSyncJob>("reservation-sync", job => job
        .WithInterval(TimeSpan.FromMinutes(5))
        .RunOnStartup()
        .PreventOverlappingExecutions());

    kit.AddJob<NotificationDispatchJob>("notification-dispatch", job => job
        .WithFixedDelay(TimeSpan.FromMinutes(1)));

    kit.AddJob<ReportJob>("nightly-report", job => job
        .WithCron("0 2 * * *", "Europe/Istanbul"));

    kit.AddJob<MonthlyBillingJob>("monthly-billing", job => job
        .MonthlyOnDay(31, new TimeOnly(10, 30), "Europe/Istanbul",
            MonthlyInvalidDayPolicy.RunOnLastAvailableDay)
        .WithMisfirePolicy(MisfirePolicy.RunImmediatelyOnce));
});
```

Also available: `DailyAt`, `WeeklyAt`, `OnLastDayOfMonth`, `OnceAt`, `AtTimes`, `AtLocalTimes`,
`Repeating` and custom `IJobSchedule` implementations. Daylight-saving gaps, short months and
missed runs are handled by explicit policies —
[scheduling](https://github.com/mFurkanHiz/ResilientWorkerKit/blob/main/docs/scheduling.md),
[monthly scheduling](https://github.com/mFurkanHiz/ResilientWorkerKit/blob/main/docs/monthly-scheduling.md).

### Retries and failure handling

```csharp
kit.AddJob<OpenTicketSaleJob>("ticket-sale-open", job => job
    .AtLocalTimes("Europe/Istanbul", new DateTime(2027, 8, 15, 10, 0, 0))

    // In memory, inside one execution: ride out a short upstream hiccup.
    .WithRetry(r => { r.MaxRetries = 2; r.BaseDelay = TimeSpan.FromSeconds(5); })

    // Durable: if the execution still failed, run it again in 5 minutes, up to 3 times.
    // With a durable store (EF Core) the planned retry survives a restart in between.
    .RetryLater(maxAttempts: 3, delay: TimeSpan.FromMinutes(5)));
```

Unknown exceptions are treated as transient and retried. Throw `PermanentJobException` for
failures a retry cannot fix, and use `DeadLetterOnFailure()` to keep a record of executions that
failed for good —
[failure handling](https://github.com/mFurkanHiz/ResilientWorkerKit/blob/main/docs/failure-handling.md).

### Checkpoints and idempotency

```csharp
public sealed record SyncCheckpoint(string? ContinuationToken);

public sealed class ReservationSyncJob(IReservationApi api, ReservationLedger ledger) : IWorkerJob
{
    public async Task ExecuteAsync(JobExecutionContext context, CancellationToken cancellationToken)
    {
        var checkpoint = await context.Checkpoints.GetAsync<SyncCheckpoint>(cancellationToken);
        var page = await api.GetReservationsAsync(checkpoint?.ContinuationToken, cancellationToken);

        foreach (var reservation in page.Items)
        {
            var key = $"reservation:{reservation.Id}:v{reservation.Version}";
            if (await context.Idempotency.TryAcquireAsync(key, cancellationToken)
                != IdempotencyAcquireResult.Acquired)
            {
                continue; // already processed (or in progress elsewhere): no second side effect
            }

            ledger.Reconcile(reservation);
            await context.Idempotency.MarkCompletedAsync(key, cancellationToken);
        }

        // Only after the whole page succeeded:
        await context.Checkpoints.SaveAsync(new SyncCheckpoint(page.NextContinuationToken), cancellationToken);
    }
}
```

A failed batch never advances the checkpoint, so the next execution retries exactly the
unfinished work; the idempotency records skip items that were already done —
[checkpoints](https://github.com/mFurkanHiz/ResilientWorkerKit/blob/main/docs/checkpoints.md),
[idempotency](https://github.com/mFurkanHiz/ResilientWorkerKit/blob/main/docs/idempotency.md).

### Durable persistence (EF Core)

```csharp
using Microsoft.EntityFrameworkCore;
using ResilientWorkerKit.EntityFrameworkCore;

builder.Services.AddResilientWorkerKit(kit =>
{
    // UseSqlite comes from the Microsoft.EntityFrameworkCore.Sqlite package.
    kit.UseEntityFrameworkCore(db => db.UseSqlite("Data Source=worker.db"));
    // or: db.UseSqlServer(connectionString)

    kit.AddJob<ReservationSyncJob>("reservation-sync", job => job
        .WithInterval(TimeSpan.FromMinutes(5)));
});
```

The kit uses five tables; the host application owns their migrations. `AutoCreateSchema` exists
for demos and tests —
[persistence](https://github.com/mFurkanHiz/ResilientWorkerKit/blob/main/docs/persistence.md).

### HTTP clients

```csharp
using ResilientWorkerKit.Http;

builder.Services.AddResilientApiClient<IReservationApi, ReservationApiClient>("reservations", o =>
{
    o.BaseAddress = new Uri("https://api.example.com/");
    o.AttemptTimeout = TimeSpan.FromSeconds(10);
    o.EnableIdempotencyKey = true;     // Idempotency-Key on POST/PUT/PATCH, stable across retries
    o.ApiKeyHeaderName = "X-Api-Key";  // value comes from your IApiKeyProvider registration
});
```

Inside the client, `await response.EnsureApiSuccessAsync(cancellationToken)` throws an
`ApiRequestException` that the engine classifies as transient or permanent —
[API integration](https://github.com/mFurkanHiz/ResilientWorkerKit/blob/main/docs/api-integration.md).

### Health checks

```csharp
using ResilientWorkerKit.HealthChecks;

builder.Services.AddHealthChecks().AddResilientWorkerKit();
// ...
app.MapHealthChecks("/health");
```

A job that has never run is Healthy, consecutive failures make it Degraded and then Unhealthy,
and an execution running longer than `StuckAfter` (or twice the job's timeout) is reported as
possibly stuck. Thresholds are set per job with `WithHealthThresholds(...)` —
[health checks](https://github.com/mFurkanHiz/ResilientWorkerKit/blob/main/docs/health-checks.md),
[observability](https://github.com/mFurkanHiz/ResilientWorkerKit/blob/main/docs/observability.md).

## Requirements

- Target frameworks: `net10.0` and `net8.0`. Each target gets framework-matched
  `Microsoft.Extensions.*` dependencies. .NET 8 reached end of support in November 2026; the
  `net8.0` target is kept for hosts that have not moved yet and will be removed in a future
  major version.
- A .NET Generic Host (Worker Service or ASP.NET Core application).
- For durable state: an EF Core relational provider (tested with SQLite and SQL Server).

## Limitations

- **No exactly-once execution** — at-least-once + checkpoints + idempotency, by design.
- **Single active host instance** — job locking is in-process; two instances against one
  database can run the same job twice. (The `RetryLater` queue is lease-based and already safe
  across instances; the engine as a whole is not.)
- **No dashboard or admin API**, and job definitions live in code. A manual-trigger extension
  point (`IManualJobTrigger`) exists; an HTTP surface around it does not.
- **Not a job queue or workflow engine** — no fire-and-forget enqueueing, inter-job dependencies,
  fan-out/fan-in or compensation. Hangfire, Quartz.NET or Temporal fit those needs better.

Full list: [limitations](https://github.com/mFurkanHiz/ResilientWorkerKit/blob/main/docs/limitations.md),
[scope](https://github.com/mFurkanHiz/ResilientWorkerKit/blob/main/docs/scope.md).

## Samples

| Sample | Shows |
|---|---|
| [MultiJob.Worker](https://github.com/mFurkanHiz/ResilientWorkerKit/tree/main/samples/MultiJob.Worker) | Six jobs with six schedule types in one host; a flaky job retries while the others keep running. |
| [ReservationReconciliation.Worker](https://github.com/mFurkanHiz/ResilientWorkerKit/tree/main/samples/ReservationReconciliation.Worker) | SQLite persistence, an embedded fake API that returns 500s and a 429 with `Retry-After`, checkpoint resume, dead letters and a health endpoint. |

```bash
git clone https://github.com/mFurkanHiz/ResilientWorkerKit.git
cd ResilientWorkerKit
dotnet run --project samples/ReservationReconciliation.Worker
```

Then open `http://localhost:5210/` for per-job status and `/health` for the health check. Run it
twice: the second run reports `ledgerSideEffects: 0`, because the idempotency records survived in
SQLite.

## Documentation

| Topic | |
|---|---|
| Background | [Problem analysis](https://github.com/mFurkanHiz/ResilientWorkerKit/blob/main/docs/problem-analysis.md): the failure patterns of hand-written workers that the kit addresses |
| Concepts | [Architecture](https://github.com/mFurkanHiz/ResilientWorkerKit/blob/main/docs/architecture.md) · [Execution semantics](https://github.com/mFurkanHiz/ResilientWorkerKit/blob/main/docs/execution-semantics.md) · [Public API](https://github.com/mFurkanHiz/ResilientWorkerKit/blob/main/docs/public-api.md) · [FAQ and design notes](https://github.com/mFurkanHiz/ResilientWorkerKit/blob/main/docs/faq.md) |
| Scheduling | [Scheduling](https://github.com/mFurkanHiz/ResilientWorkerKit/blob/main/docs/scheduling.md) · [Monthly scheduling](https://github.com/mFurkanHiz/ResilientWorkerKit/blob/main/docs/monthly-scheduling.md) |
| Reliability | [Failure handling](https://github.com/mFurkanHiz/ResilientWorkerKit/blob/main/docs/failure-handling.md) · [Checkpoints](https://github.com/mFurkanHiz/ResilientWorkerKit/blob/main/docs/checkpoints.md) · [Idempotency](https://github.com/mFurkanHiz/ResilientWorkerKit/blob/main/docs/idempotency.md) |
| Integration | [Persistence](https://github.com/mFurkanHiz/ResilientWorkerKit/blob/main/docs/persistence.md) · [API integration](https://github.com/mFurkanHiz/ResilientWorkerKit/blob/main/docs/api-integration.md) · [Health checks](https://github.com/mFurkanHiz/ResilientWorkerKit/blob/main/docs/health-checks.md) · [Observability](https://github.com/mFurkanHiz/ResilientWorkerKit/blob/main/docs/observability.md) |
| Operations | [Security](https://github.com/mFurkanHiz/ResilientWorkerKit/blob/main/docs/security.md) · [Testing your jobs](https://github.com/mFurkanHiz/ResilientWorkerKit/blob/main/docs/testing.md) · [Limitations](https://github.com/mFurkanHiz/ResilientWorkerKit/blob/main/docs/limitations.md) · [Roadmap](https://github.com/mFurkanHiz/ResilientWorkerKit/blob/main/docs/roadmap.md) |

Release notes: [CHANGELOG](https://github.com/mFurkanHiz/ResilientWorkerKit/blob/main/CHANGELOG.md).

## Building and testing

```bash
dotnet build
dotnet test
```

Unit and integration tests run on `net10.0` and `net8.0`, on Linux and Windows, for every push
to `main` and every pull request. Integration tests use a real Generic Host, a real SQLite
database that survives restarts and a real HTTP server; on Linux the store tests also run against
SQL Server. Scheduling tests use `FakeTimeProvider`, so DST, leap-year and month-end cases run in
milliseconds. Coverage is collected in CI (coverlet, Linux leg, both suites): about 86% of lines,
79% of branches and 93% of methods for 2.0.0, varying by a few tenths between runs. See
[testing](https://github.com/mFurkanHiz/ResilientWorkerKit/blob/main/docs/testing.md).

Bug reports and pull requests are welcome via
[GitHub issues](https://github.com/mFurkanHiz/ResilientWorkerKit/issues).

## License

[MIT](https://github.com/mFurkanHiz/ResilientWorkerKit/blob/main/LICENSE)
