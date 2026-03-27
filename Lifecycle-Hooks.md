Lifecycle hooks let you react to job state transitions. Implement one or more hook interfaces on a class and register it as a state handler.

## Available Hooks

| Interface | Triggered When | Event Type |
|-----------|---------------|------------|
| `IOnEnqueued` | Job enters the queue | `ExecutionEvent` |
| `IOnProcessing` | Job starts processing | `ExecutionEvent` |
| `IOnSucceeded` | Job completes successfully | `ExecutionSucceededEvent` |
| `IOnFailed` | Job fails with an exception | `ExecutionFailedEvent` |
| `IOnRetrying` | Failed job is retried | `ExecutionRetryingEvent` |
| `IOnCancelled` | Job is cancelled or deleted | `ExecutionEvent` |

## Event Properties

All events inherit from `ExecutionEvent`:

| Property | Type | Description |
|----------|------|-------------|
| `JobId` | `string` | Hangfire job identifier |
| `CustomId` | `string` | Business identifier, or `null` |
| `HandlerType` | `Type` | The handler type that processed the job |
| `Duration` | `TimeSpan` | Time elapsed since processing started |

`ExecutionSucceededEvent` inherits all properties above.

`ExecutionFailedEvent` adds:

| Property | Type | Description |
|----------|------|-------------|
| `Exception` | `Exception` | The exception that caused the failure |

`ExecutionRetryingEvent` adds:

| Property | Type | Description |
|----------|------|-------------|
| `AttemptNumber` | `int` | The 1-based retry attempt number |

## Creating a State Handler

A single class can implement multiple hook interfaces:

```csharp
using ExecutionFlow.Abstractions;
using ExecutionFlow.Abstractions.Events;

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
        Console.WriteLine($"Job {e.JobId} failed after {e.Duration.TotalSeconds:F1}s: {e.Exception.Message}");

        // Alert admin on failure
        _dispatcher.Publish(new AdminAlertEvent
        {
            Message = $"Job failed: {e.HandlerType.Name} - {e.Exception.Message}",
            CustomId = e.CustomId
        });
    }

    public void OnRetrying(ExecutionRetryingEvent e)
    {
        Console.WriteLine($"Job {e.JobId} retry attempt #{e.AttemptNumber}");
    }

    public void OnCancelled(ExecutionEvent e)
    {
        Console.WriteLine($"Job {e.JobId} was cancelled");
    }
}
```

## Registering State Handlers

```csharp
options.AddStateHandler<JobMonitor>();
```

Or by type:

```csharp
options.AddStateHandler(typeof(JobMonitor));
```

State handlers are registered as `Transient` in DI and support constructor injection.

## Filtering by Handler Type

React only to specific handler failures:

```csharp
using ExecutionFlow.Abstractions;
using ExecutionFlow.Abstractions.Events;

public class PaymentFailureHandler : IOnFailed
{
    private readonly INotificationService _notifications;

    public PaymentFailureHandler(INotificationService notifications)
    {
        _notifications = notifications;
    }

    public void OnFailed(ExecutionFailedEvent e)
    {
        if (e.HandlerType != typeof(PaymentHandler))
            return;

        _notifications.SendUrgent(
            $"Payment {e.CustomId} failed: {e.Exception.Message}");
    }
}
```

## Complete Setup Example

```csharp
using ExecutionFlow.Hangfire;
using ExecutionFlow.Hangfire.DependencyInjection;
using Hangfire;

builder.Services.AddHangfire(config => config.UseSqlServerStorage(connectionString));
builder.Services.AddHangfireServer();

builder.Services.AddHangfireToExecutionFlow(options =>
{
    options.Scan(typeof(PaymentHandler).Assembly);
    options.AddStateHandler<JobMonitor>();
    options.AddStateHandler<PaymentFailureHandler>();
});
```
