`IEventDispatcher` is the core contract for publishing events: code that publishes depends only on `ExecutionFlow`, and the provider decides where the job waits and which process runs its handler. Custom IDs (`ICustomIdEvent`), custom names (`ICustomNameEvent`), the ID format and the deduplication rules are core concepts too.

> **Provider support:** Hangfire (the local host runs only recurring handlers). See [Architecture and Providers](Architecture-and-Providers#provider-support).

The examples use the Hangfire provider.

## Contents

- [Prerequisites](#prerequisites)
- [Publishing Events](#publishing-events)
- [Handler Routing](#handler-routing)
- [Custom ID (Job Tracking)](#custom-id-job-tracking)
- [ID format](#id-format)
- [Custom Display Name (Dashboard)](#custom-display-name-dashboard)
- [Deduplication](#deduplication)
- [Dispatching from Inside a Handler](#dispatching-from-inside-a-handler)

## Prerequisites

The examples are the `Program.cs` of a project created with `dotnet new web` (implicit usings on), or a `.cs` file added to it:

```bash
dotnet add package ExecutionFlow.Hangfire.DependencyInjection
dotnet add package Hangfire.AspNetCore
dotnet add package Hangfire.SqlServer
```

## Publishing Events

`Publish` enqueues a job now; `Schedule` enqueues it after a delay (`TimeSpan`) or at a date (`DateTimeOffset`). Passing a `null` event throws `ArgumentNullException`.

```csharp
using ExecutionFlow.Abstractions;
using ExecutionFlow.Hangfire.DependencyInjection;
using Hangfire;

var builder = WebApplication.CreateBuilder(args);
var connectionString = builder.Configuration.GetConnectionString("hangfire");

builder.Services.AddHangfire(config => config.UseSqlServerStorage(connectionString));
builder.Services.AddHangfireServer();
builder.Services.AddHangfireToExecutionFlow(options => options.Scan(typeof(ReminderHandler).Assembly));

var app = builder.Build();

app.MapPost("/reminders/now", (IEventDispatcher dispatcher) =>
{
    PublishResult result = dispatcher.Publish(new ReminderEvent { UserId = "user-123" });
    return Results.Ok(new { result.JobId, result.Enqueued });
});

app.MapPost("/reminders/later", (IEventDispatcher dispatcher) =>
{
    var result = dispatcher.Schedule(new ReminderEvent { UserId = "user-123" }, TimeSpan.FromMinutes(30));
    return Results.Ok(new { result.JobId, result.Enqueued });
});

app.MapPost("/reminders/new-year", (IEventDispatcher dispatcher) =>
{
    var result = dispatcher.Schedule(new ReminderEvent { UserId = "user-123" },
        new DateTimeOffset(2026, 12, 31, 9, 0, 0, TimeSpan.Zero));
    return Results.Ok(new { result.JobId, result.Enqueued });
});

app.Run();

public class ReminderEvent
{
    public string UserId { get; set; }
}

public class ReminderHandler : IHandler<ReminderEvent>
{
    public Task HandleAsync(FlowContext<ReminderEvent> context, CancellationToken ct)
    {
        context.Log.Info("Reminding {UserId}", context.Event.UserId);
        return Task.CompletedTask;
    }
}
```

### Publish Result

| Property | Type | Description |
|----------|------|-------------|
| `JobId` | `string` | The non-empty custom ID if the event implements `ICustomIdEvent`; otherwise the internal job ID. `null` if skipped. |
| `Enqueued` | `bool` | `true` if the job was actually enqueued. |

> **When is `Enqueued` false?** Only when **all** of the following are true: the event implements `ICustomIdEvent` with a non-empty `CustomId`, the effective deduplication behavior is `SkipIfExists`, and an active job with the same `CustomId` exists. In all other cases, the job is always enqueued.

## Handler Routing

The handler is chosen by the **compile-time type** of the event (the generic `TEvent`), not by its runtime type. Only exact matches count; base classes and interfaces aren't searched:

```csharp
using ExecutionFlow.Abstractions;

public class OrderPublisher
{
    private readonly IEventDispatcher _dispatcher;

    public OrderPublisher(IEventDispatcher dispatcher) => _dispatcher = dispatcher;

    public void Examples()
    {
        _dispatcher.Publish(new OrderCreated());          // runs the OrderCreated handler
        OrderCreated e = new OrderCreatedExpress();
        _dispatcher.Publish(e);                           // runs the OrderCreated handler
        _dispatcher.Publish(new OrderCreatedExpress());   // fails when the job runs: no handler for OrderCreatedExpress
        object o = new OrderCreated();
        _dispatcher.Publish(o);                           // fails when the job runs: no handler for System.Object
    }
}

public class OrderCreated
{
}

public class OrderCreatedExpress : OrderCreated
{
}

public class OrderCreatedHandler : IHandler<OrderCreated>
{
    public Task HandleAsync(FlowContext<OrderCreated> context, CancellationToken ct) => Task.CompletedTask;
}
```

When publishing from generic code (a list of `object` or of an interface type), call `Publish` with the concrete type.

By default, a job whose event type has no registered handler on the consumer **fails without retries**. Set `RetryUnregisteredEventJobs = true` if consumers with different handlers share a queue.

## Custom ID (Job Tracking)

Associate a business identifier with a job to track, cancel or retry it later. Implement `ICustomIdEvent` on the event:

```csharp
using ExecutionFlow.Abstractions;

public class PaymentEvent : ICustomIdEvent
{
    public string OrderId { get; set; }
    public decimal Amount { get; set; }

    public string CustomId => $"payment-{OrderId}";
}

public class PaymentHandler : IHandler<PaymentEvent>
{
    public Task HandleAsync(FlowContext<PaymentEvent> context, CancellationToken ct) => Task.CompletedTask;
}

public class PaymentService
{
    private readonly IEventDispatcher _dispatcher;
    private readonly IExecutionManager _executionManager;

    public PaymentService(IEventDispatcher dispatcher, IExecutionManager executionManager)
    {
        _dispatcher = dispatcher;
        _executionManager = executionManager;
    }

    public void Pay()
    {
        var result = _dispatcher.Publish(new PaymentEvent { OrderId = "ORD-456", Amount = 99.90m });
        // result.JobId == "payment-ORD-456"

        bool running = _executionManager.IsRunning("payment-ORD-456");
        bool cancelled = _executionManager.Cancel("payment-ORD-456");
    }
}
```

A `null` or empty `CustomId` means the event has no custom ID: `JobId` is the internal job ID and deduplication doesn't apply.

In Hangfire, the custom ID is stored with the job in the same storage operation, so a job never exists without it (with Hangfire's default `BackgroundJobClient`).

> ⚠️ **Attention:** `FlowContext.SetCustomId` is obsolete since 2.0 and will be removed in 3.0. Set the custom ID on the event: deduplication only uses the ID known at publish time. See [Migrating from 1.x to 2.0](Migrating-from-1.x-to-2.0#step-4-replace-setcustomid).

## ID format

Every ID follows the same format: custom IDs, recurring job IDs (`Id = ...`, `HandlerBuilder.Id`, `IJobIdGenerator`) and the IDs given to `IsRunning`, `IsPending`, `Cancel`, `Retry` and `Trigger`. An ID can contain:

- letters and digits of any language, accents included (`order-ação-42`, `注文`);
- the characters ``_ - . + ` [ ] , =`` and the space;
- no space at the start or end.

Anything else throws `ArgumentException` before anything is stored or read: line breaks and other control characters, invisible characters, and symbols such as `: / \ "` or `{ }`. A `null` ID in a query or `Trigger` throws `ArgumentNullException`. The rule keeps IDs taken from request data from forging log lines. Every type's full name (nested `Outer+Inner`, generic, accented) is a valid ID, so default recurring IDs always pass.

```csharp
using ExecutionFlow.Abstractions;

public class TenantOrderEvent : ICustomIdEvent
{
    public string TenantId { get; set; }
    public string OrderId { get; set; }

    public string CustomId => $"tenant-{TenantId}-order-{OrderId}";   // valid
    // public string CustomId => $"tenant:{TenantId}";                // ':' throws ArgumentException on Publish
}
```

## Custom Display Name (Dashboard)

Give a job a meaningful name by implementing `ICustomNameEvent` (namespace `ExecutionFlow.Abstractions` since 2.0). An event can implement it together with `ICustomIdEvent`:

```csharp
using ExecutionFlow.Abstractions;

public class InvoiceEvent : ICustomIdEvent, ICustomNameEvent
{
    public string InvoiceNumber { get; set; }
    public string CustomerName { get; set; }

    public string CustomId => $"invoice-{InvoiceNumber}";
    public string CustomName => $"Generate invoice {InvoiceNumber} for {CustomerName}";
}

public class InvoiceHandler : IHandler<InvoiceEvent>
{
    public Task HandleAsync(FlowContext<InvoiceEvent> context, CancellationToken ct) => Task.CompletedTask;
}

// dispatcher.Publish(new InvoiceEvent { InvoiceNumber = "INV-2025-001", CustomerName = "Acme Corp" });
// Dashboard shows: "Generate invoice INV-2025-001 for Acme Corp"
```

In Hangfire, the name appears in the dashboard when it's wired with `UseExecutionFlowJobNames` (see [Hangfire Configuration](Hangfire-Configuration#hangfire-dashboard-integration)).

A non-empty `CustomName` always wins: nothing else (attributes, options or the execution plan) renames that job. In Hangfire, only when `CustomName` is `null` or empty does the name fall back to Hangfire's `[JobDisplayName]` on `HandleAsync`, then the handler's `[DisplayName]`, then the event's `[DisplayName]` when the handler isn't registered in the process hosting the dashboard, and finally the type's full name (`IJobIdGenerator`). See [Job Name Resolution Order](Hangfire-Configuration#job-name-resolution-order).

> The execution plan's `DisplayName(...)` only applies to recurring handlers: event (queue) handlers can't be added to a plan, so a plan never renames an event job.

## Deduplication

Prevent a second job for the same `CustomId` while one is still **active**. A job is active while it's enqueued, scheduled (including a failed job waiting for an automatic retry), awaiting or processing.

Set a global default with `options.DeduplicationBehavior`, and override it per event type with `[Deduplication]` (the attribute wins):

```csharp
using ExecutionFlow.Abstractions;
using ExecutionFlow.Attributes;
using ExecutionFlow.Hangfire.DependencyInjection;
using Hangfire;

var builder = WebApplication.CreateBuilder(args);
var connectionString = builder.Configuration.GetConnectionString("hangfire");

builder.Services.AddHangfire(config => config.UseSqlServerStorage(connectionString));
builder.Services.AddHangfireServer();
builder.Services.AddHangfireToExecutionFlow(options =>
{
    options.Scan(typeof(SyncUserHandler).Assembly);
    options.DeduplicationBehavior = DeduplicationBehavior.SkipIfExists;   // global default
});

var app = builder.Build();

app.MapPost("/users/{id}/sync", (string id, IEventDispatcher dispatcher) =>
{
    var result = dispatcher.Publish(new SyncUserEvent { UserId = id });
    // First call: Enqueued == true, JobId == "sync-user-{id}"
    // Again while the first is active: Enqueued == false, JobId == null
    return result.Enqueued ? Results.Accepted() : Results.Conflict("Already queued");
});

app.Run();

public class SyncUserEvent : ICustomIdEvent
{
    public string UserId { get; set; }
    public string CustomId => $"sync-user-{UserId}";
}

[Deduplication(DeduplicationBehavior.ReplaceExisting)]   // per event type, wins over the global default
public class RecalculateCartEvent : ICustomIdEvent
{
    public string CartId { get; set; }
    public string CustomId => $"cart-{CartId}";
}

public class SyncUserHandler : IHandler<SyncUserEvent>
{
    public Task HandleAsync(FlowContext<SyncUserEvent> context, CancellationToken ct) => Task.CompletedTask;
}

public class RecalculateCartHandler : IHandler<RecalculateCartEvent>
{
    public Task HandleAsync(FlowContext<RecalculateCartEvent> context, CancellationToken ct) => Task.CompletedTask;
}
```

| Behavior | When an active job with the same custom ID exists |
|----------|----------------------|
| `Disabled` (default) | Always enqueues a new job |
| `SkipIfExists` | Returns `Enqueued = false`, the original job continues |
| `ReplaceExisting` | Deletes the active job, enqueues the new one |

### Lock options (Hangfire)

The Hangfire provider gives each custom ID a reservation key in its storage, checked and written under a short distributed lock per custom ID. Publishes of different custom IDs never wait on each other.

| Option | Type | Default | Description |
|---|---|---|---|
| `DeduplicationLockTimeout` | `TimeSpan` | 1 s | Maximum wait for the lock. On timeout, `Publish` throws `DistributedLockTimeoutException` |
| `CreateOnDeduplicationLockTimeout` | `bool` | `false` | Create the job without deduplication on timeout, logging a warning, instead of throwing |

Keep in mind:

- `ReplaceExisting` on a job that is already **processing** marks it deleted, but the running handler only stops if it observes its `CancellationToken`. Otherwise both run.
- If the process crashes between creating the job and writing the reservation key, one duplicate is possible. Handlers that must not run twice should be idempotent.
- Jobs created by 1.x have no reservation key, so deduplication doesn't see them.

## Dispatching from Inside a Handler

Handlers can inject `IEventDispatcher` to chain events:

```csharp
using ExecutionFlow.Abstractions;

public class OrderPlacedEvent
{
    public string OrderId { get; set; }
    public string CustomerEmail { get; set; }
}

public class ConfirmationEmailEvent
{
    public string To { get; set; }
    public string OrderId { get; set; }
}

public class FollowUpEvent
{
    public string OrderId { get; set; }
}

public class OrderPlacedHandler : IHandler<OrderPlacedEvent>
{
    private readonly IEventDispatcher _dispatcher;

    public OrderPlacedHandler(IEventDispatcher dispatcher)
    {
        _dispatcher = dispatcher;
    }

    public Task HandleAsync(FlowContext<OrderPlacedEvent> context, CancellationToken ct)
    {
        context.Log.Info("Order {OrderId} placed", context.Event.OrderId);

        _dispatcher.Publish(new ConfirmationEmailEvent { To = context.Event.CustomerEmail, OrderId = context.Event.OrderId });
        _dispatcher.Schedule(new FollowUpEvent { OrderId = context.Event.OrderId }, TimeSpan.FromHours(24));

        context.Log.Success("Order processed and notifications scheduled");
        return Task.CompletedTask;
    }
}

public class ConfirmationEmailHandler : IHandler<ConfirmationEmailEvent>
{
    public Task HandleAsync(FlowContext<ConfirmationEmailEvent> context, CancellationToken ct) => Task.CompletedTask;
}

public class FollowUpHandler : IHandler<FollowUpEvent>
{
    public Task HandleAsync(FlowContext<FollowUpEvent> context, CancellationToken ct) => Task.CompletedTask;
}
```
