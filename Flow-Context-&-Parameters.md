`FlowContext` is the execution context passed to every handler. It provides access to the event payload, logger, and a mutable parameter dictionary.

## FlowContext&lt;TEvent&gt; (Event Handlers)

Available in `IHandler<TEvent>`:

```csharp
using ExecutionFlow.Abstractions;

public class OrderHandler : IHandler<OrderCreatedEvent>
{
    public async Task HandleAsync(FlowContext<OrderCreatedEvent> context, CancellationToken ct)
    {
        // Access the event payload
        var order = context.Event;

        // Log messages
        context.Log.Info($"Processing order {order.OrderId}");

        // Set a custom ID for tracking
        context.SetCustomId($"order-{order.OrderId}");

        // Read/write parameters
        context.Parameters["ProcessedBy"] = Environment.MachineName;
    }
}
```

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `Event` | `TEvent` | The event payload |
| `CustomId` | `string` | The custom business ID, if set |
| `Log` | `IExecutionLogger` | Logger for console output |
| `Parameters` | `FlowParameters` | Mutable parameter dictionary |

### Methods

| Method | Description |
|--------|-------------|
| `SetCustomId(string id)` | Sets the custom business identifier for this job |

## FlowContext (Recurring Handlers)

Available in `IHandler` (non-generic):

```csharp
using ExecutionFlow.Abstractions;
using ExecutionFlow.Attributes;

[Recurring("0 * * * *")]
public class HourlyReportHandler : IHandler
{
    public async Task HandleAsync(FlowContext context, CancellationToken ct)
    {
        context.Log.Info("Generating hourly report");
        context.Parameters["ReportTime"] = DateTime.UtcNow;
    }
}
```

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `Log` | `IExecutionLogger` | Logger for console output |
| `Parameters` | `FlowParameters` | Mutable parameter dictionary |

## FlowParameters

A case-insensitive dictionary with support for read-only infrastructure keys (set by the framework). Custom parameters can be added, modified, and removed freely.

```csharp
public async Task HandleAsync(FlowContext<MyEvent> context, CancellationToken ct)
{
    // Add custom parameters
    context.Parameters["CorrelationId"] = Guid.NewGuid().ToString();
    context.Parameters["BatchSize"] = 100;

    // Read parameters
    if (context.Parameters.TryGetValue("CorrelationId", out var correlationId))
        context.Log.Info($"Correlation: {correlationId}");

    // Check existence
    bool hasKey = context.Parameters.ContainsKey("CorrelationId");

    // Remove parameters
    context.Parameters.Remove("BatchSize");

    // Count
    int count = context.Parameters.Count;

    // Iterate
    foreach (var kvp in context.Parameters)
        context.Log.Debug($"{kvp.Key} = {kvp.Value}");

    // Infrastructure parameters are READ-ONLY
    // context.Parameters["PerformContext"] = null; // throws InvalidOperationException
}
```

### Infrastructure vs Custom Parameters

| Type | Set By | Modifiable | Examples |
|------|--------|------------|----------|
| Infrastructure | Framework | No (read-only) | `PerformContext`, `EventName` |
| Custom | Handler code | Yes | Any key you add |

Attempting to modify or remove an infrastructure parameter throws `InvalidOperationException`.
