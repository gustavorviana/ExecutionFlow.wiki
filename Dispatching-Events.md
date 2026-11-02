Events are dispatched through `IEventDispatcher`, which enqueues them as background jobs for processing by their registered handlers.

## Publishing Events

### Fire-and-Forget

```csharp
using ExecutionFlow.Abstractions;

public class OrderController
{
    private readonly IEventDispatcher _dispatcher;

    public OrderController(IEventDispatcher dispatcher)
    {
        _dispatcher = dispatcher;
    }

    public IResult CreateOrder(OrderRequest request)
    {
        _dispatcher.Publish(new OrderCreatedEvent
        {
            OrderId = request.Id,
            Total = request.Total
        });

        return Results.Ok("Order enqueued");
    }
}
```

### Delayed (TimeSpan)

```csharp
// Process after 30 minutes
_dispatcher.Schedule(new SendReminderEvent
{
    UserId = "user-123",
    Message = "Don't forget to complete your profile"
}, TimeSpan.FromMinutes(30));
```

### Scheduled (DateTimeOffset)

```csharp
// Process at a specific date and time
_dispatcher.Schedule(new SendReportEvent
{
    ReportType = "Monthly"
}, new DateTimeOffset(2025, 12, 31, 9, 0, 0, TimeSpan.Zero));
```

### Publish Result

All `Publish` and `Schedule` methods return a `PublishResult`:

```csharp
var result = _dispatcher.Publish(new MyEvent());

if (result.Enqueued)
    Console.WriteLine($"Job {result.JobId} enqueued");
else
    Console.WriteLine("Job was skipped (duplicate exists)");
```

| Property | Type | Description |
|----------|------|-------------|
| `JobId` | `string` | Custom ID if the event implements `ICustomIdEvent`; otherwise the internal job ID. `null` if skipped. |
| `Enqueued` | `bool` | `true` if the job was actually enqueued. |

> **When is `Enqueued` false?** Only when **all** of the following are true: the event implements `ICustomIdEvent`, deduplication is enabled (`DeduplicationBehavior.SkipIfExists`), and a job with the same `CustomId` is already running or pending. In all other cases, the job is always enqueued.

## Custom ID (Job Tracking)

Associate a business identifier with a job to track, cancel, or retry it later.

### Via ICustomIdEvent

Implement `ICustomIdEvent` on your event class:

```csharp
using ExecutionFlow.Abstractions;

public class PaymentEvent : ICustomIdEvent
{
    public string OrderId { get; set; }
    public decimal Amount { get; set; }

    public string CustomId => $"payment-{OrderId}";
}
```

```csharp
dispatcher.Publish(new PaymentEvent { OrderId = "ORD-456", Amount = 99.90m });

// Later, track by custom ID
executionManager.IsRunning("payment-ORD-456");
executionManager.Cancel("payment-ORD-456");
```

### Via SetCustomId (Dynamic)

Set the custom ID inside the handler at runtime:

```csharp
using ExecutionFlow.Abstractions;

public class ImportHandler : IHandler<ImportEvent>
{
    public async Task HandleAsync(FlowContext<ImportEvent> context, CancellationToken ct)
    {
        var batchId = Guid.NewGuid().ToString("N");
        context.SetCustomId($"import-{batchId}");

        context.Log.Info($"Import started with batch {batchId}");
        // ...
    }
}
```

## Custom Display Name (Dashboard)

Show a meaningful name in the Hangfire Dashboard instead of the generic type name:

```csharp
using ExecutionFlow.Hangfire;

public class NotificationEvent : ICustomNameEvent
{
    public string UserId { get; set; }
    public string Channel { get; set; }

    public string CustomName => $"Notify {UserId} via {Channel}";
}
```

The `CustomName` is displayed in the Hangfire Dashboard job list (requires wiring the dashboard with `UseExecutionFlowJobNames` — see [Configuration](Configuration#hangfire-dashboard-integration)).

A non-empty `CustomName` always wins: nothing else (attributes, options or the execution plan) renames that job. Only when `CustomName` is `null` or empty does the name fall back to Hangfire's `[JobDisplayName]` on `HandleAsync`, then the handler's `[DisplayName]`, then the event's `[DisplayName]` when the handler isn't registered in the process hosting the dashboard, and finally the type's full name (`IJobIdGenerator`). See [Job Name Resolution Order](Configuration#job-name-resolution-order).

> The execution plan's `DisplayName(...)` only applies to recurring handlers: event (queue) handlers can't be added to a plan, so a plan never renames an event job.

## Combining Custom ID and Custom Name

An event can implement both interfaces:

```csharp
using ExecutionFlow.Abstractions;
using ExecutionFlow.Hangfire;

public class InvoiceEvent : ICustomIdEvent, ICustomNameEvent
{
    public string InvoiceNumber { get; set; }
    public string CustomerName { get; set; }

    public string CustomId => $"invoice-{InvoiceNumber}";
    public string CustomName => $"Generate invoice {InvoiceNumber} for {CustomerName}";
}
```

```csharp
dispatcher.Publish(new InvoiceEvent
{
    InvoiceNumber = "INV-2025-001",
    CustomerName = "Acme Corp"
});

// Track by custom ID
executionManager.IsRunning("invoice-INV-2025-001");

// Dashboard shows: "Generate invoice INV-2025-001 for Acme Corp"
```

## Deduplication

Prevent duplicate jobs when the same `CustomId` is already running or pending.

### Configuration

```csharp
options.DeduplicationBehavior = DeduplicationBehavior.SkipIfExists;
```

| Behavior | When duplicate exists |
|----------|----------------------|
| `Disabled` (default) | Always enqueues a new job |
| `SkipIfExists` | Returns `Enqueued = false`, original job continues |
| `ReplaceExisting` | Cancels existing job, enqueues new one |

### Example

```csharp
using ExecutionFlow.Abstractions;
using ExecutionFlow.Hangfire;

// Event with custom ID for deduplication
public class SyncUserEvent : ICustomIdEvent
{
    public string UserId { get; set; }
    public string CustomId => $"sync-user-{UserId}";
}
```

```csharp
// Configuration
options.DeduplicationBehavior = DeduplicationBehavior.SkipIfExists;
```

```csharp
// First publish: enqueued
var first = dispatcher.Publish(new SyncUserEvent { UserId = "42" });
// first.Enqueued == true, first.JobId == "sync-user-42"

// Second publish while first is still running/pending: skipped
var second = dispatcher.Publish(new SyncUserEvent { UserId = "42" });
// second.Enqueued == false, second.JobId == null
```

> Deduplication requires the event to implement `ICustomIdEvent` or the handler to call `context.SetCustomId()`. Events without a custom ID are always enqueued.

## Dispatching from Inside a Handler

Handlers can inject `IEventDispatcher` to chain events:

```csharp
using ExecutionFlow.Abstractions;

public class OrderCreatedHandler : IHandler<OrderCreatedEvent>
{
    private readonly IEventDispatcher _dispatcher;

    public OrderCreatedHandler(IEventDispatcher dispatcher)
    {
        _dispatcher = dispatcher;
    }

    public async Task HandleAsync(FlowContext<OrderCreatedEvent> context, CancellationToken ct)
    {
        context.Log.Info($"Order {context.Event.OrderId} created");

        // Chain: send confirmation email
        _dispatcher.Publish(new SendEmailEvent
        {
            To = context.Event.CustomerEmail,
            Subject = $"Order {context.Event.OrderId} confirmed"
        });

        // Chain: schedule a follow-up reminder
        _dispatcher.Schedule(new SendReminderEvent
        {
            OrderId = context.Event.OrderId
        }, TimeSpan.FromHours(24));

        context.Log.Success("Order processed and notifications scheduled");
    }
}
```

## Minimal API Example

```csharp
using ExecutionFlow.Abstractions;

app.MapPost("/api/orders", (CreateOrderRequest request, IEventDispatcher dispatcher) =>
{
    var result = dispatcher.Publish(new OrderCreatedEvent
    {
        OrderId = Guid.NewGuid().ToString(),
        Total = request.Total
    });

    return Results.Ok(new { result.JobId, result.Enqueued });
});

app.MapPost("/api/reminders", (ReminderRequest request, IEventDispatcher dispatcher) =>
{
    var result = dispatcher.Schedule(
        new SendReminderEvent { UserId = request.UserId },
        TimeSpan.FromMinutes(request.DelayMinutes));

    return Results.Ok(new { result.JobId, result.Enqueued });
});
```
