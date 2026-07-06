The isolated producer-only setup publishes jobs to a **separate Hangfire storage** without interfering with any existing Hangfire configuration in the process. No global filters, recurring jobs, or server are registered.

Use this when your application only needs to enqueue jobs that will be processed by a separate consumer service.

## With DI (Separate Storage)

```csharp
using ExecutionFlow.Hangfire.DependencyInjection;
using Hangfire;
using Hangfire.SqlServer;

var builder = WebApplication.CreateBuilder(args);

// Separate storage for ExecutionFlow - does NOT touch GlobalConfiguration
var executionFlowStorage = new SqlServerStorage(
    builder.Configuration.GetConnectionString("executionflow-hangfire"));

builder.Services.AddExecutionFlowDispatcher(
    _ => executionFlowStorage,
    options =>
    {
        options.Scan(typeof(SendEmailHandler).Assembly);
    });

var app = builder.Build();

app.MapPost("/api/emails", (SendEmailRequest request, IEventDispatcher dispatcher) =>
{
    var result = dispatcher.Publish(new SendEmailEvent
    {
        To = request.To,
        Subject = request.Subject
    });

    return Results.Ok(new { result.JobId, result.Enqueued });
});

app.Run();
```

## With DI (No Configuration)

If you only need to publish events and the handler assembly is already referenced:

```csharp
using ExecutionFlow.Hangfire.DependencyInjection;
using Hangfire;
using Hangfire.SqlServer;

var builder = WebApplication.CreateBuilder(args);

var storage = new SqlServerStorage(
    builder.Configuration.GetConnectionString("hangfire"));

builder.Services.AddExecutionFlowDispatcher(_ => storage);

var app = builder.Build();

app.MapPost("/api/messages", (MessageRequest request, IEventDispatcher dispatcher) =>
{
    var result = dispatcher.Publish(new SendMessageEvent
    {
        From = request.From,
        Content = request.Content,
        SentAt = DateTime.UtcNow
    });

    return Results.Ok(new { result.JobId, result.Enqueued });
});

app.Run();
```

## Without DI

```csharp
using ExecutionFlow.Hangfire;
using Hangfire.SqlServer;

var storage = new SqlServerStorage("Server=myserver;Database=HangfireJobs;...");

var setup = new HangfireSetup();
setup.Configure(options =>
{
    options.Scan(typeof(SendEmailHandler).Assembly);
});

var dispatcher = setup.BuildDispatcherOnly(storage);

// Publish events
dispatcher.Publish(new SendEmailEvent
{
    To = "user@mail.com",
    Subject = "Welcome"
});

// Schedule events
dispatcher.Schedule(
    new SendReminderEvent { UserId = "user-42" },
    TimeSpan.FromHours(1));
```

## Coexisting with an Existing Hangfire Instance

This is the key benefit of the isolated setup. Your application may already use Hangfire for other purposes. The producer-only setup creates its own storage connection and does not register any global filters or modify `GlobalConfiguration`:

```csharp
using ExecutionFlow.Hangfire.DependencyInjection;
using Hangfire;
using Hangfire.SqlServer;

var builder = WebApplication.CreateBuilder(args);

// Existing Hangfire setup for other jobs (untouched)
builder.Services.AddHangfire(config =>
    config.UseSqlServerStorage(
        builder.Configuration.GetConnectionString("main-hangfire")));
builder.Services.AddHangfireServer();

// ExecutionFlow uses a completely separate database
var executionFlowStorage = new SqlServerStorage(
    builder.Configuration.GetConnectionString("executionflow-hangfire"));

builder.Services.AddExecutionFlowDispatcher(
    _ => executionFlowStorage,
    options =>
    {
        options.Scan(typeof(OrderCreatedHandler).Assembly);
    });

var app = builder.Build();
app.Run();
```

The two Hangfire instances (main and ExecutionFlow) are completely independent. They use different databases and do not share any state.

## What Gets Registered

| Service | Lifetime |
|---------|----------|
| `IEventDispatcher` | Singleton |
| `IJobIdGenerator` | Singleton |
| `IHangfireJobName` | Singleton |
| `IExecutionFlowRegistry` | Singleton |

**Not registered** (compared to full setup):
- `IHangfireDispatcher`
- `IRecurringTrigger`
- `IExecutionManager`
- Hangfire filters
- Recurring jobs
- State handlers
- Handler types in DI

Shared services (`IExecutionFlowRegistry`, `IHangfireJobName`, `IJobIdGenerator`) are registered with `TryAdd` semantics: if `AddHangfireToExecutionFlow` is also used in the same container, the full setup's registrations win regardless of call order.

## Dashboard Job Names on Producer Hosts

If the producer exposes a Hangfire Dashboard, use the naming extension:

```csharp
app.UseHangfireDashboard("/hangfire",
    options: new DashboardOptions().UseExecutionFlowJobNames(app.Services));
```

When the producer does not register the handlers (they live only in the consumer), event jobs are named after the **event type** (its `[DisplayName]` attribute or type name), and recurring jobs after the handler type carried in the job arguments. Dashboards hosted on the consumer show the handler's registered display name as usual.
