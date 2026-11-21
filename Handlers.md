Handlers are the core of ExecutionFlow. There are two types: **Event Handlers** for fire-and-forget or scheduled work, and **Recurring Handlers** for work on a schedule (cron or interval). A handler depends only on the core `ExecutionFlow` package and doesn't know which provider runs it: the same class runs in [Hangfire](Hangfire-Configuration), in the [local host](Local-Hosting), or in any future provider.

> **Provider support:** event handlers: Hangfire. Recurring handlers: Hangfire, local host. See [Architecture and Providers](Architecture-and-Providers#provider-support).

## Prerequisites

Handler classes are `.cs` files in a project that references only `ExecutionFlow`. The `Program.cs` examples register them in the Hangfire provider, in a project created with `dotnet new web` (implicit usings on):

```bash
dotnet add package ExecutionFlow.Hangfire.DependencyInjection
dotnet add package Hangfire.AspNetCore
dotnet add package Hangfire.SqlServer
```

## Event Handler (`IHandler<TEvent>`)

Processes a single event published with `Publish()` or `Schedule()`. The event payload is in `context.Event`.

```csharp
using ExecutionFlow.Abstractions;

public class OrderCreatedEvent
{
    public string OrderId { get; set; }
    public decimal Total { get; set; }
}

public class OrderCreatedHandler : IHandler<OrderCreatedEvent>
{
    public Task HandleAsync(FlowContext<OrderCreatedEvent> context, CancellationToken ct)
    {
        var order = context.Event;
        context.Log.Info("Processing order {OrderId} ({Total})", order.OrderId, order.Total);

        // your business logic here

        context.Log.Success("Order processed");
        return Task.CompletedTask;
    }
}
```

### Constructor Injection

Handlers are registered as `Transient` in DI. You can inject any dependency:

```csharp
using ExecutionFlow.Abstractions;
using ExecutionFlow.Hangfire.DependencyInjection;
using Hangfire;

var builder = WebApplication.CreateBuilder(args);
var connectionString = builder.Configuration.GetConnectionString("hangfire");

builder.Services.AddSingleton<IEmailService, ConsoleEmailService>();
builder.Services.AddHangfire(config => config.UseSqlServerStorage(connectionString));
builder.Services.AddHangfireServer();
builder.Services.AddHangfireToExecutionFlow(options => options.Scan(typeof(SendEmailHandler).Assembly));

builder.Build().Run();

public interface IEmailService
{
    Task SendAsync(string to, string subject, CancellationToken ct);
}

public class ConsoleEmailService : IEmailService
{
    public Task SendAsync(string to, string subject, CancellationToken ct)
    {
        Console.WriteLine($"Email to {to}: {subject}");
        return Task.CompletedTask;
    }
}

public class SendEmailEvent
{
    public string To { get; set; }
    public string Subject { get; set; }
}

public class EmailSentEvent
{
    public string To { get; set; }
}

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

public class EmailSentHandler : IHandler<EmailSentEvent>
{
    public Task HandleAsync(FlowContext<EmailSentEvent> context, CancellationToken ct) => Task.CompletedTask;
}
```

### Provider Attributes (Hangfire)

A provider can read its own attributes from the handler class. The Hangfire provider propagates Hangfire's native attributes automatically; other providers ignore them. Prefer the core attributes when one exists: `[NoOverlap]` from the core package can replace `[DisableConcurrentExecution]` (see [Recurring Jobs](Recurring-Jobs#prevent-overlapping-runs)).

```csharp
using ExecutionFlow.Abstractions;
using Hangfire;

public class PaymentEvent
{
    public string OrderId { get; set; }
}

[Queue("critical")]
[AutomaticRetry(Attempts = 3, DelaysInSeconds = new[] { 60, 300, 900 })]
[DisableConcurrentExecution(300)]
public class PaymentHandler : IHandler<PaymentEvent>
{
    public Task HandleAsync(FlowContext<PaymentEvent> context, CancellationToken ct)
    {
        context.Log.Info("Processing payment {OrderId}", context.Event.OrderId);
        return Task.CompletedTask;
    }
}
```

## Recurring Handler (`IHandler`)

Runs on a schedule. Uses the non-generic `IHandler` interface and needs exactly one schedule: `[Recurring("<cron>")]`, `[RecurringInterval("hh:mm:ss")]`, or `Cron`/`Interval` in the [execution plan](Execution-Plan). A recurring handler without a schedule, or with both attributes, fails at `Configure`.

```csharp
using System.ComponentModel;
using ExecutionFlow.Abstractions;
using ExecutionFlow.Attributes;

[Recurring("*/5 * * * *")]                          // cron: every 5 minutes
[DisplayName("Data Sync")]
public class DataSyncHandler : IHandler
{
    public Task HandleAsync(FlowContext context, CancellationToken ct)
    {
        context.Log.Info("Syncing data...");
        context.Log.Success("Sync complete");
        return Task.CompletedTask;
    }
}

[RecurringInterval("00:15:00", Id = "price-sync")]  // interval: every 15 minutes, with a stable ID
public class PriceSyncHandler : IHandler
{
    public Task HandleAsync(FlowContext context, CancellationToken ct) => Task.CompletedTask;
}
```

See [Recurring Jobs](Recurring-Jobs) for intervals, schedules below one minute, time zones and overlap control, and [Execution Plan](Execution-Plan) for handlers that wait for others.

### Control and Trigger Recurring Jobs (Hangfire)

```csharp
using ExecutionFlow.Abstractions;
using ExecutionFlow.Attributes;
using ExecutionFlow.Hangfire;
using ExecutionFlow.Hangfire.DependencyInjection;
using Hangfire;

var builder = WebApplication.CreateBuilder(args);
var connectionString = builder.Configuration.GetConnectionString("hangfire");

builder.Services.AddHangfire(config => config.UseSqlServerStorage(connectionString));
builder.Services.AddHangfireServer();
builder.Services.AddHangfireToExecutionFlow(options =>
{
    options.Scan(typeof(DailyCleanupHandler).Assembly);
    options.GlobalRecurringAutoRun = true;                       // default: run every recurring job on schedule
    options.GetPlanOf<ManualOnlyHandler>().Enabled(false);       // only via Trigger (SetJobAutoRun<T> is obsolete)
    options.DisableRecurringRetries = true;                      // default: no automatic retries
    options.RemoveOrphanRecurringJobs = true;                    // remove ExecutionFlow recurring jobs no longer in code
});

var app = builder.Build();

app.MapPost("/admin/cleanup", (IRecurringTrigger trigger) =>
{
    trigger.Trigger(typeof(DailyCleanupHandler));   // by handler type
    trigger.Trigger("manual-only");                 // or by job ID (the attribute's Id, or the full type name)
    return Results.Accepted();
});

app.Run();

[Recurring("0 0 * * *")]
public class DailyCleanupHandler : IHandler
{
    public Task HandleAsync(FlowContext context, CancellationToken ct)
    {
        context.Log.Success("Cleanup complete");
        return Task.CompletedTask;
    }
}

[Recurring("* * * * *", Id = "manual-only")]
public class ManualOnlyHandler : IHandler
{
    public Task HandleAsync(FlowContext context, CancellationToken ct)
    {
        context.Log.Warning("Manual handler triggered");
        return Task.CompletedTask;
    }
}
```

## Assembly Scanning

| Call | Registers |
|---|---|
| `options.Scan(assembly)` | Every handler in the assembly |
| `options.Scan(assembly, type => ...)` | The handlers matching the predicate, e.g. `type => type.Namespace.StartsWith("MyApp.Handlers")` |
| `options.Add(typeof(MyHandler))` | One handler |

### Scan Rules

- Each event type (`TEvent`) can only have **one** handler. If an event needs several independent actions, publish one event per action: each gets its own job, retries and name.
- A handler class cannot implement both `IHandler` and `IHandler<TEvent>`.
- A handler class cannot implement `IHandler<T1>` and `IHandler<T2>` for different event types.
- Abstract classes and interfaces are skipped.
- The handler is chosen by the compile-time type of the published event. See [Dispatching Events → Handler Routing](Dispatching-Events#handler-routing).
