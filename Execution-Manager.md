`IExecutionManager` is the core contract to query, cancel and retry jobs, so an API or admin screen can manage jobs without depending on a provider. Event jobs are identified by a **string ID**: the provider's job ID or the custom ID (the provider's ID is matched first). Recurring jobs are identified by **handler type** (`Type`).

> **Provider support:** Hangfire (full and producer-only setups). See [Architecture and Providers](Architecture-and-Providers#provider-support). The examples use the Hangfire provider.

An ID outside the [ID format](Dispatching-Events#id-format) throws `ArgumentException`. A `null` ID throws `ArgumentNullException`, and an empty or whitespace-only ID throws `ArgumentException`, instead of returning `false`.

## Prerequisites

The example is the `Program.cs` of a project created with `dotnet new web` (implicit usings on):

```bash
dotnet add package ExecutionFlow.Hangfire.DependencyInjection
dotnet add package Hangfire.AspNetCore
dotnet add package Hangfire.SqlServer
```

In Hangfire, `IExecutionManager` is registered by `AddHangfireToExecutionFlow` and, since 2.0, by `AddExecutionFlowDispatcher` (producer-only). Without DI, use `setup.ExecutionManager`.

## Methods

| Method | Returns | Description |
|---|---|---|
| `IsRunning(string id)` / `IsRunning(Type handler)` | `bool` | The job is processing |
| `IsPending(string id)` / `IsPending(Type handler)` | `bool` | The job is waiting in a queue |
| `Cancel(string id)` / `Cancel(Type handler)` | `bool` | Deletes a scheduled, enqueued or processing job; `true` if one was found |
| `Retry(string id)` / `Retry(Type handler)` | `bool` | Requeues a failed job; `true` if one was found |
| `GetJobs(JobState state)` | `IEnumerable<JobInfo>` | ExecutionFlow jobs in a state, read lazily |
| `CountJobs(JobState state)` | `long` | Jobs in a state (whole storage) |
| `GetStateSummary()` | `JobStateSummary` | Counts of every state (whole storage) |

## Example: a Job Status API

```csharp
using ExecutionFlow.Abstractions;
using ExecutionFlow.Attributes;
using ExecutionFlow.Hangfire.DependencyInjection;
using Hangfire;

var builder = WebApplication.CreateBuilder(args);
var connectionString = builder.Configuration.GetConnectionString("hangfire");

builder.Services.AddHangfire(config => config.UseSqlServerStorage(connectionString));
builder.Services.AddHangfireServer();
builder.Services.AddHangfireToExecutionFlow(options => options.Scan(typeof(PaymentHandler).Assembly));

var app = builder.Build();

// Event jobs, by job ID or custom ID
app.MapGet("/jobs/{id}", (string id, IExecutionManager manager) =>
{
    try
    {
        return Results.Ok(new
        {
            isRunning = manager.IsRunning(id),
            isPending = manager.IsPending(id)
        });
    }
    catch (ArgumentException ex)   // ID outside the ID format
    {
        return Results.BadRequest(ex.Message);
    }
});

app.MapDelete("/jobs/{id}", (string id, IExecutionManager manager) =>
    manager.Cancel(id) ? Results.Ok("Job cancelled") : Results.NotFound());

app.MapPost("/jobs/{id}/retry", (string id, IExecutionManager manager) =>
    manager.Retry(id) ? Results.Ok("Job retried") : Results.NotFound("No failed job found"));

// Recurring jobs, by handler type
app.MapGet("/recurring/data-sync", (IExecutionManager manager) => Results.Ok(new
{
    isRunning = manager.IsRunning(typeof(DataSyncHandler)),
    isPending = manager.IsPending(typeof(DataSyncHandler))
}));

app.MapDelete("/recurring/data-sync", (IExecutionManager manager) =>
    manager.Cancel(typeof(DataSyncHandler)) ? Results.Ok() : Results.NotFound());

// Listing and counting
app.MapGet("/jobs/state/{state}", (JobState state, IExecutionManager manager) =>
{
    var jobs = manager.GetJobs(state)
        .Take(50)
        .Select(j => new
        {
            j.JobId,
            j.CustomId,
            Name = j.EventTypeName ?? j.HandlerType?.Name,
            j.IsRecurring,
            j.State,
            j.StateChangedAt
        })
        .ToList();

    return Results.Ok(new { count = manager.CountJobs(state), jobs });
});

app.MapGet("/jobs/summary", (IExecutionManager manager) =>
{
    var summary = manager.GetStateSummary();
    return Results.Ok(new
    {
        summary.Enqueued,
        summary.Processing,
        summary.Scheduled,
        summary.Succeeded,
        summary.Failed,
        summary.Cancelled
    });
});

app.Run();

public class PaymentEvent : ICustomIdEvent
{
    public string OrderId { get; set; }
    public string CustomId => $"payment-{OrderId}";
}

public class PaymentHandler : IHandler<PaymentEvent>
{
    public Task HandleAsync(FlowContext<PaymentEvent> context, CancellationToken ct) => Task.CompletedTask;
}

[Recurring("*/5 * * * *")]
public class DataSyncHandler : IHandler
{
    public Task HandleAsync(FlowContext context, CancellationToken ct) => Task.CompletedTask;
}
```

## Cancelling Jobs

`Cancel` deletes a **scheduled**, enqueued or processing job, e.g. one created with `Schedule(..., TimeSpan.FromDays(3))`. In Hangfire, passing the exact Hangfire job ID (the `JobId` from `PublishResult` when there's no custom ID) deletes it directly, without scanning.

> 💡 **Tip:** a processing job marked as cancelled only stops if the handler observes its `CancellationToken`.

On a producer-only host, a cancelled job fires **no lifecycle hooks**, and its deduplication reservation key is released on the next publish of that custom ID, not immediately.

## Listing and Counting

`GetJobs` returns only ExecutionFlow jobs and is **lazy**: it reads from storage page by page as you enumerate, so memory stays bounded. Page with `Skip`/`Take`. Keep in mind:

- enumerating twice queries the storage twice (call `.ToList()` to reuse the result);
- a storage connection stays open while the enumeration runs, so if each item needs slow processing, call `.ToList()` first;
- it isn't a snapshot: jobs changing state during the enumeration may be skipped or repeated.

In Hangfire, `CountJobs` and `GetStateSummary` come from Hangfire's statistics and cover the **whole storage**, including jobs not created by ExecutionFlow, so they can be higher than what `GetJobs` returns. For `PrerequisitesNotMet`, `GetJobs` returns an empty sequence and `CountJobs` returns 0: Hangfire keeps no list for custom states.

### JobInfo Properties

| Property | Type | Description |
|----------|------|-------------|
| `JobId` | `string` | The provider's job identifier |
| `CustomId` | `string` | Business identifier (from `ICustomIdEvent`), or `null` |
| `EventTypeName` | `string` | Event type name; `null` for recurring jobs |
| `EventType` | `Type` | Event type; `null` if unavailable and for recurring jobs |
| `HandlerType` | `Type` | The handler type (set for recurring jobs) |
| `IsRecurring` | `bool` | Whether this is a recurring job execution |
| `State` | `JobState` | Current job state |
| `StateChangedAt` | `DateTimeOffset?` | Timestamp of the last state change |

## Job States

| State | Description |
|-------|-------------|
| `Enqueued` | Waiting in the queue to be processed |
| `Processing` | Currently being processed |
| `Succeeded` | Completed successfully |
| `Failed` | Failed during execution |
| `Cancelled` | Cancelled or deleted |
| `Scheduled` | Waiting for its time: created with `Schedule(...)`, or a failed job waiting for an automatic retry (new in 2.0) |
| `PrerequisitesNotMet` | A dependent of the [execution plan](Execution-Plan) skipped because a prerequisite had no new cycle (new in 2.0) |
