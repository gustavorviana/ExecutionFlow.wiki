Lifecycle hooks let you react to job state transitions. The hook interfaces and their events live in the core (`ExecutionFlow.Abstractions.Events`), so a hook class depends only on `ExecutionFlow`; the provider fires them. Implement one or more hook interfaces on a class and register it as a state handler.

> **Provider support:** Hangfire. See [Architecture and Providers](Architecture-and-Providers#provider-support). The examples use the Hangfire provider.

## Prerequisites

The examples are the `Program.cs` of a project created with `dotnet new web` (implicit usings on), or a `.cs` file added to it:

```bash
dotnet add package ExecutionFlow.Hangfire.DependencyInjection
dotnet add package Hangfire.AspNetCore
dotnet add package Hangfire.SqlServer
```

## Available Hooks

| Interface | Fires when | Event type |
|-----------|---------------|------------|
| `IOnEnqueued` | The job is enqueued (not a retry) | `ExecutionEvent` |
| `IOnProcessing` | A worker starts the job | `ExecutionEvent` |
| `IOnSucceeded` | The job succeeds | `ExecutionSucceededEvent` |
| `IOnRetrying` | A failed attempt is scheduled to run again (once per retry), or a failed job is requeued manually | `ExecutionRetryingEvent` |
| `IOnFailed` | The job fails **for good**: no retries left (including when the retry policy deletes it) | `ExecutionFailedEvent` |
| `IOnCancelled` | The job is deleted (cancelled) | `ExecutionEvent` |

## Event Properties

All events inherit from `ExecutionEvent`:

| Property | Type | Description |
|----------|------|-------------|
| `JobId` | `string` | The provider's job identifier |
| `CustomId` | `string` | Business identifier, or `null` |
| `HandlerType` | `Type` | The handler type that processed the job |

`ExecutionSucceededEvent` adds:

| Property | Type | Description |
|----------|------|-------------|
| `Duration` | `TimeSpan` | How long the successful attempt took |

`ExecutionFailedEvent` adds:

| Property | Type | Description |
|----------|------|-------------|
| `Exception` | `Exception` | The exception of the last attempt |
| `Duration` | `TimeSpan` | How long the last attempt took |

`ExecutionRetryingEvent` adds:

| Property | Type | Description |
|----------|------|-------------|
| `AttemptNumber` | `int` | The 1-based retry attempt number |
| `Exception` | `Exception` | The exception of the failed attempt; `null` for a manual requeue |
| `Duration` | `TimeSpan` | How long the failed attempt took |

> ⚠️ **Changed in 2.0:** `Duration` was removed from `ExecutionEvent`, and `OnFailed` no longer fires for intermediate failures. See [Migrating from 1.x to 2.0](Migrating-from-1.x-to-2.0#step-7-review-lifecycle-hooks).

## Creating and Registering a State Handler

A single class can implement several hook interfaces. State handlers are registered as `Transient` in DI and support constructor injection. Register them with `AddStateHandler<T>()` (or `AddStateHandler(typeof(T))`):

```csharp
using ExecutionFlow.Abstractions;
using ExecutionFlow.Abstractions.Events;
using ExecutionFlow.Hangfire.DependencyInjection;
using Hangfire;

var builder = WebApplication.CreateBuilder(args);
var connectionString = builder.Configuration.GetConnectionString("hangfire");

builder.Services.AddHangfire(config => config.UseSqlServerStorage(connectionString));
builder.Services.AddHangfireServer();
builder.Services.AddHangfireToExecutionFlow(options =>
{
    options.Scan(typeof(JobMonitor).Assembly);
    options.AddStateHandler<JobMonitor>();
});

builder.Build().Run();

public class JobMonitor : IOnFailed, IOnSucceeded, IOnRetrying, IOnCancelled
{
    private readonly IEventDispatcher _dispatcher;

    public JobMonitor(IEventDispatcher dispatcher)
    {
        _dispatcher = dispatcher;
    }

    public void OnSucceeded(ExecutionSucceededEvent e)
    {
        Console.WriteLine($"Job {e.JobId} succeeded in {e.Duration.TotalSeconds:F1}s");
    }

    public void OnFailed(ExecutionFailedEvent e)
    {
        // No retry follows: alert an admin through a job, so the hook stays fast
        _dispatcher.Publish(new AdminAlertEvent
        {
            Message = $"Job failed: {e.HandlerType.Name} - {e.Exception.Message}"
        });
    }

    public void OnRetrying(ExecutionRetryingEvent e)
    {
        Console.WriteLine($"Job {e.JobId} retry attempt #{e.AttemptNumber}: {e.Exception?.Message}");
    }

    public void OnCancelled(ExecutionEvent e)
    {
        Console.WriteLine($"Job {e.JobId} was cancelled");
    }
}

public class AdminAlertEvent
{
    public string Message { get; set; }
}

public class AdminAlertHandler : IHandler<AdminAlertEvent>
{
    public Task HandleAsync(FlowContext<AdminAlertEvent> context, CancellationToken ct)
    {
        context.Log.Warning("Admin alert: {Message}", context.Event.Message);
        return Task.CompletedTask;
    }
}
```

## Filtering by Handler Type

Hooks receive every job. To react only to one handler, check `HandlerType`:

```csharp
using ExecutionFlow.Abstractions;
using ExecutionFlow.Abstractions.Events;

public class PaymentFailureHandler : IOnFailed
{
    public void OnFailed(ExecutionFailedEvent e)
    {
        if (e.HandlerType != typeof(PaymentHandler))
            return;

        Console.WriteLine($"Payment {e.CustomId} failed: {e.Exception.Message}");
    }
}

public class PaymentEvent : ICustomIdEvent
{
    public string OrderId { get; set; }
    public string CustomId => $"payment-{OrderId}";
}

public class PaymentHandler : IHandler<PaymentEvent>
{
    public Task HandleAsync(FlowContext<PaymentEvent> context, CancellationToken ct) => Task.CompletedTask;
}
```

## Things to Know (Hangfire)

- **Where hooks run.** Hooks run inside Hangfire's state transition, in the process where it happens. `OnEnqueued` for a publish runs in the **producer**. Producer-only hosts (`BuildDispatcherOnly` / `AddExecutionFlowDispatcher`) fire **no** hooks. All other hooks run on the server processing the job.
- **Scheduled jobs.** A job created with `Schedule(...)` fires no hook until it's due (`OnEnqueued`). To record the schedule itself, use the `PublishResult` returned by `Schedule`.
- **Execution plan.** A dependent skipped because its prerequisites weren't met (`PrerequisitesNotMet`) fires no hook. See [Execution Plan](Execution-Plan).
- **Keep hooks fast.** They run inside the state transition. Hand heavy work to `Publish`, as `JobMonitor` does above.
- **To veto or change a job's state**, write a Hangfire filter instead of a hook.

## Handle Hook Errors

Hook errors never affect the job. Each hook runs in isolation: if it throws, the other hooks still run and the job's state change goes on. Errors are written with `Trace.TraceWarning`, or sent to your own handler:

```csharp
using ExecutionFlow.Abstractions.Events;
using ExecutionFlow.Hangfire.DependencyInjection;
using Hangfire;

var builder = WebApplication.CreateBuilder(args);
var connectionString = builder.Configuration.GetConnectionString("hangfire");

builder.Services.AddHangfire(config => config.UseSqlServerStorage(connectionString));
builder.Services.AddHangfireServer();
builder.Services.AddHangfireToExecutionFlow(options =>
{
    options.Scan(typeof(FlakyHook).Assembly);
    options.AddStateHandler<FlakyHook>();
    options.HookErrorHandler = error =>
        Console.WriteLine($"Hook {error.HookType.Name} ({error.HookInterface.Name}) failed for job {error.Event.JobId}: {error.Exception.Message}");
});

builder.Build().Run();

public class FlakyHook : IOnSucceeded
{
    public void OnSucceeded(ExecutionSucceededEvent e) => throw new InvalidOperationException("boom");
}
```

| `HookErrorContext` property | Description |
|---|---|
| `HookType` | The state handler class that threw |
| `HookInterface` | The hook interface being called (`IOnFailed`, ...) |
| `Event` | The `ExecutionEvent` passed to the hook |
| `Exception` | The exception thrown |
