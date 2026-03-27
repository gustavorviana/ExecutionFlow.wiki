`IExecutionManager` provides methods to query, cancel, and retry background jobs. Event jobs are identified by **custom ID** (`string`); recurring jobs are identified by **handler type** (`Type`).

## Setup

`IExecutionManager` is automatically registered when using DI:

```csharp
using ExecutionFlow.Abstractions;

public class JobController
{
    private readonly IExecutionManager _manager;

    public JobController(IExecutionManager manager)
    {
        _manager = manager;
    }
}
```

## Checking Job Status

### Event Jobs (by Custom ID)

```csharp
// Is the job currently processing?
bool running = _manager.IsRunning("payment-ORD-123");

// Is the job enqueued, waiting to be processed?
bool pending = _manager.IsPending("payment-ORD-123");
```

### Recurring Jobs (by Handler Type)

```csharp
// Is the recurring job currently processing?
bool running = _manager.IsRunning(typeof(DataSyncHandler));

// Is the recurring job enqueued, waiting to be processed?
bool pending = _manager.IsPending(typeof(DataSyncHandler));
```

## Cancelling Jobs

### Event Jobs

```csharp
_manager.Cancel("payment-ORD-123");
```

### Recurring Jobs

```csharp
_manager.Cancel(typeof(DataSyncHandler));
```

## Retrying Failed Jobs

Re-enqueues a failed job for reprocessing. Returns `true` if the job was found and re-enqueued.

### Event Jobs

```csharp
bool retried = _manager.Retry("payment-ORD-123");
if (!retried)
    Console.WriteLine("No failed job found with that ID");
```

### Recurring Jobs

```csharp
bool retried = _manager.Retry(typeof(DataSyncHandler));
```

## Querying Jobs

### Get Jobs by State

```csharp
using ExecutionFlow.Abstractions;

var failedJobs = _manager.GetJobs(JobState.Failed);

foreach (var job in failedJobs)
{
    Console.WriteLine($"Job {job.JobId}:");
    Console.WriteLine($"  Custom ID:    {job.CustomId}");
    Console.WriteLine($"  Event Type:   {job.EventTypeName}");
    Console.WriteLine($"  Is Recurring: {job.IsRecurring}");
    Console.WriteLine($"  State:        {job.State}");
    Console.WriteLine($"  Changed At:   {job.StateChangedAt}");
}
```

### JobInfo Properties

| Property | Type | Description |
|----------|------|-------------|
| `JobId` | `string` | Hangfire job identifier |
| `CustomId` | `string` | Business identifier (from `ICustomIdEvent`), or `null` |
| `EventTypeName` | `string` | Event type name as string |
| `EventType` | `Type` | Event type, or `null` if unavailable |
| `IsRecurring` | `bool` | Whether this is a recurring service execution |
| `State` | `JobState` | Current job state |
| `StateChangedAt` | `DateTimeOffset?` | Timestamp of the last state change |

### Count Jobs by State

```csharp
long failedCount = _manager.CountJobs(JobState.Failed);
long processingCount = _manager.CountJobs(JobState.Processing);
```

### Get Summary of All States

```csharp
var summary = _manager.GetStateSummary();

Console.WriteLine($"Enqueued:   {summary.Enqueued}");
Console.WriteLine($"Processing: {summary.Processing}");
Console.WriteLine($"Succeeded:  {summary.Succeeded}");
Console.WriteLine($"Failed:     {summary.Failed}");
Console.WriteLine($"Cancelled:  {summary.Cancelled}");
```

## Job States

| State | Description |
|-------|-------------|
| `Enqueued` | Waiting in the queue to be processed |
| `Processing` | Currently being processed |
| `Succeeded` | Completed successfully |
| `Failed` | Failed during execution |
| `Cancelled` | Cancelled or deleted |

## Full API Example

```csharp
using ExecutionFlow.Abstractions;

app.MapGet("/api/jobs/status/{customId}", (string customId, IExecutionManager manager) =>
{
    return Results.Ok(new
    {
        isRunning = manager.IsRunning(customId),
        isPending = manager.IsPending(customId)
    });
});

app.MapPost("/api/jobs/cancel/{customId}", (string customId, IExecutionManager manager) =>
{
    manager.Cancel(customId);
    return Results.Ok("Job cancelled");
});

app.MapPost("/api/jobs/retry/{customId}", (string customId, IExecutionManager manager) =>
{
    var retried = manager.Retry(customId);
    return retried ? Results.Ok("Job retried") : Results.NotFound("No failed job found");
});

app.MapGet("/api/jobs/summary", (IExecutionManager manager) =>
{
    var summary = manager.GetStateSummary();
    return Results.Ok(new
    {
        summary.Enqueued,
        summary.Processing,
        summary.Succeeded,
        summary.Failed,
        summary.Cancelled
    });
});

app.MapGet("/api/jobs/{state}", (JobState state, IExecutionManager manager) =>
{
    var jobs = manager.GetJobs(state).Select(j => new
    {
        j.JobId,
        j.CustomId,
        j.EventTypeName,
        j.IsRecurring,
        j.StateChangedAt
    });

    return Results.Ok(jobs);
});
```
