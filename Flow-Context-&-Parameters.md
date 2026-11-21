`FlowContext` is the execution context passed to every handler. It gives the event payload, the logger, which job and attempt is running, and a parameter dictionary for this execution.

The examples are `.cs` files in a project that references `ExecutionFlow` (the handler classes need nothing else). The `GetPerformContext()` example also needs `ExecutionFlow.Hangfire`.

## FlowContext&lt;TEvent&gt; (Event Handlers)

Available in `IHandler<TEvent>`:

```csharp
using ExecutionFlow.Abstractions;

public class OrderCreatedEvent
{
    public string OrderId { get; set; }
}

public class OrderHandler : IHandler<OrderCreatedEvent>
{
    public Task HandleAsync(FlowContext<OrderCreatedEvent> context, CancellationToken ct)
    {
        var order = context.Event;

        context.Log.Info("Processing order {OrderId}, job {JobId}, attempt {Attempt}",
            order.OrderId, context.JobId, context.AttemptNumber);   // attempt 1 = first run, 2 = first retry

        context.Parameters["ProcessedBy"] = Environment.MachineName;
        return Task.CompletedTask;
    }
}
```

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `Event` | `TEvent` | The event payload |
| `CustomId` | `string` | The custom ID of the job, if any |
| `JobId` | `string` | The job ID; `null` outside Hangfire (new in 2.0) |
| `AttemptNumber` | `int` | 1 for the first run, 2 for the first retry (new in 2.0) |
| `Log` | `IExecutionLogger` | Logger (see [Console Logging & Progress Bars](Console-Logging-&-Progress-Bars)) |
| `Parameters` | `FlowParameters` | Values for this execution |

### Methods

| Method | Description |
|--------|-------------|
| `SetCustomId(string id)` | **Obsolete since 2.0, removed in 3.0.** Set the custom ID on the event with `ICustomIdEvent`: deduplication only uses the ID given at publish time. See [Migrating from 1.x to 2.0](Migrating-from-1.x-to-2.0#step-4-replace-setcustomid). |

## FlowContext (Recurring Handlers)

Available in `IHandler` (non-generic):

```csharp
using ExecutionFlow.Abstractions;
using ExecutionFlow.Attributes;

[Recurring("0 * * * *")]
public class HourlyReportHandler : IHandler
{
    public Task HandleAsync(FlowContext context, CancellationToken ct)
    {
        context.Log.Info("Generating hourly report, job {JobId}", context.JobId);
        context.Parameters["ReportTime"] = DateTime.UtcNow;
        return Task.CompletedTask;
    }
}
```

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `JobId` | `string` | The job ID; `null` outside Hangfire |
| `AttemptNumber` | `int` | 1 for the first run, 2 for the first retry |
| `Log` | `IExecutionLogger` | Logger |
| `Parameters` | `FlowParameters` | Values for this execution |

## Access Hangfire's PerformContext

When you really need Hangfire, use the extension from `ExecutionFlow.Hangfire`. It returns `null` outside Hangfire (for example in the [local host](Local-Hosting)):

```csharp
using ExecutionFlow.Abstractions;
using ExecutionFlow.Attributes;
using ExecutionFlow.Hangfire;

[Recurring("*/5 * * * *")]
public class ServerInfoHandler : IHandler
{
    public Task HandleAsync(FlowContext context, CancellationToken ct)
    {
        var performContext = context.GetPerformContext();
        context.Log.Info("Running on server {ServerId}", performContext?.ServerId);
        return Task.CompletedTask;
    }
}
```

## FlowParameters

`Parameters` holds values for **this execution only**: they aren't persisted, passed to retries or shared with other jobs. The logger sees the same instance, so they're a good place for logging hints. Keys are case-insensitive.

```csharp
using ExecutionFlow.Abstractions;

public class MyEvent
{
}

public class MyHandler : IHandler<MyEvent>
{
    public Task HandleAsync(FlowContext<MyEvent> context, CancellationToken ct)
    {
        context.Parameters["CorrelationId"] = Guid.NewGuid().ToString();
        context.Parameters["BatchSize"] = 100;

        if (context.Parameters.TryGetValue("CorrelationId", out var correlationId))
            context.Log.Info("Correlation {CorrelationId}", correlationId);

        bool hasKey = context.Parameters.ContainsKey("correlationid");   // true: keys are case-insensitive
        context.Parameters.Remove("BatchSize");

        foreach (var kvp in context.Parameters)
            context.Log.Debug("{Key} = {Value}", kvp.Key, kvp.Value);

        // Infrastructure keys are read-only, in any casing:
        // context.Parameters["PerformContext"] = null;   // throws InvalidOperationException
        // context.Parameters["performcontext"] = null;   // throws too
        return Task.CompletedTask;
    }
}
```

### Infrastructure vs Custom Parameters

| Type | Set by | Modifiable | Examples |
|------|--------|------------|----------|
| Infrastructure | Framework | No (read-only, any casing) | `PerformContext`, `CustomName` |
| Custom | Handler code | Yes | Any key you add |

Writing or removing an infrastructure parameter, in any casing, throws `InvalidOperationException`. Prefer `context.GetPerformContext()` and `ICustomNameEvent` on the event over reading these keys.
