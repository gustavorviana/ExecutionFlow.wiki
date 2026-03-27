ExecutionFlow has two handler types: **Event Handlers** for fire-and-forget or scheduled work, and **Recurring Handlers** for cron-based background tasks.

## Event Handler (`IHandler<TEvent>`)

Processes a single event published via `Publish()` or `Schedule()`. The event payload is available through `context.Event`.

```csharp
using ExecutionFlow.Abstractions;

public class OrderCreatedEvent
{
    public string OrderId { get; set; }
    public decimal Total { get; set; }
}

public class OrderCreatedHandler : IHandler<OrderCreatedEvent>
{
    public async Task HandleAsync(FlowContext<OrderCreatedEvent> context, CancellationToken ct)
    {
        var order = context.Event;
        context.Log.Info($"Processing order {order.OrderId} (${order.Total})");

        // your business logic here

        context.Log.Success("Order processed");
    }
}
```

### Constructor Injection

Handlers are registered as `Transient` in DI. You can inject any dependency:

```csharp
using ExecutionFlow.Abstractions;

public class SendEmailHandler : IHandler<SendEmailEvent>
{
    private readonly IEmailService _emailService;
    private readonly IEventDispatcher _dispatcher;

    public SendEmailHandler(IEmailService emailService, IEventDispatcher dispatcher)
    {
        _emailService = emailService;
        _dispatcher = dispatcher;
    }

    public async Task HandleAsync(FlowContext<SendEmailEvent> context, CancellationToken ct)
    {
        await _emailService.SendAsync(context.Event.To, context.Event.Subject, ct);
        context.Log.Success("Email sent");

        _dispatcher.Publish(new EmailSentEvent { To = context.Event.To });
    }
}
```

### Hangfire Attributes

Hangfire native attributes on handlers are automatically propagated:

```csharp
using ExecutionFlow.Abstractions;
using Hangfire;

[Queue("critical")]
[AutomaticRetry(Attempts = 3, DelaysInSeconds = new[] { 60, 300, 900 })]
[DisableConcurrentExecution(300)]
public class PaymentHandler : IHandler<PaymentEvent>
{
    public async Task HandleAsync(FlowContext<PaymentEvent> context, CancellationToken ct)
    {
        context.Log.Info("Processing payment...");
    }
}
```

## Recurring Handler (`IHandler`)

Runs on a cron schedule. Uses the non-generic `IHandler` interface and requires the `[Recurring]` attribute.

```csharp
using System.ComponentModel;
using ExecutionFlow.Abstractions;
using ExecutionFlow.Attributes;

[Recurring("*/5 * * * *")]
[DisplayName("Data Sync")]
public class DataSyncHandler : IHandler
{
    public async Task HandleAsync(FlowContext context, CancellationToken ct)
    {
        context.Log.Info("Syncing data...");
        // your sync logic here
        context.Log.Success("Sync complete");
    }
}
```

### Recurring with Dependencies

```csharp
using System.ComponentModel;
using ExecutionFlow.Abstractions;
using ExecutionFlow.Attributes;

[Recurring("0 0 * * *")]
[DisplayName("Daily Cleanup")]
public class DailyCleanupHandler : IHandler
{
    private readonly ICleanupService _cleanup;

    public DailyCleanupHandler(ICleanupService cleanup)
    {
        _cleanup = cleanup;
    }

    public async Task HandleAsync(FlowContext context, CancellationToken ct)
    {
        context.Log.Info("Starting daily cleanup");
        var deleted = await _cleanup.RemoveExpiredAsync(ct);
        context.Log.Success($"Cleanup complete, removed {deleted} items");
    }
}
```

### Controlling Recurring Jobs

```csharp
// Auto-start all recurring jobs when server starts (default: true)
options.GlobalRecurringAutoRun = true;

// Disable auto-start for a specific handler
options.SetJobAutoRun<ManualOnlyHandler>(false);

// Disable automatic retries for recurring jobs (default: true)
options.DisableRecurringRetries = true;

// Remove recurring jobs from Hangfire that are no longer registered in code
options.RemoveOrphanRecurringJobs = true;
```

### Triggering Recurring Jobs Manually

```csharp
using ExecutionFlow.Hangfire;

public class AdminController
{
    private readonly IRecurringTrigger _trigger;

    public AdminController(IRecurringTrigger trigger)
    {
        _trigger = trigger;
    }

    public void TriggerSync()
    {
        // By handler type
        _trigger.Trigger(typeof(DataSyncHandler));

        // Or by job ID (defaults to handler's full type name)
        _trigger.Trigger("MyApp.Handlers.DataSyncHandler");
    }
}
```

## Assembly Scanning

Register all handlers from an assembly:

```csharp
// Scan all handlers in the assembly
options.Scan(typeof(OrderCreatedHandler).Assembly);

// Scan with a filter
options.Scan(typeof(OrderCreatedHandler).Assembly, type =>
    type.Namespace.StartsWith("MyApp.Handlers"));

// Register a single handler explicitly
options.Add(typeof(OrderCreatedHandler));
```

### Scan Rules

- Each event type (`TEvent`) can only have **one** handler.
- A handler class cannot implement both `IHandler` and `IHandler<TEvent>`.
- A handler class cannot implement `IHandler<T1>` and `IHandler<T2>` for different event types.
- Abstract classes and interfaces are skipped.
