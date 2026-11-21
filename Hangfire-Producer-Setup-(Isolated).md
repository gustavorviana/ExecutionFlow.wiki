**Hangfire provider.** The isolated producer-only setup publishes jobs to a **separate Hangfire storage** without interfering with any existing Hangfire configuration in the process. No global filters, recurring jobs or server are registered.

Use it when your application only needs to enqueue jobs that a separate consumer service processes.

## Prerequisites

The examples are the `Program.cs` of a project created with `dotnet new web` (implicit usings on):

```bash
dotnet add package ExecutionFlow.Hangfire.DependencyInjection
dotnet add package Hangfire.AspNetCore
dotnet add package Hangfire.SqlServer
```

## With DI (Separate Storage)

```csharp
using ExecutionFlow.Abstractions;
using ExecutionFlow.Hangfire.DependencyInjection;
using Hangfire.SqlServer;

var builder = WebApplication.CreateBuilder(args);

// Separate storage for ExecutionFlow: does NOT touch GlobalConfiguration
var executionFlowStorage = new SqlServerStorage(builder.Configuration.GetConnectionString("executionflow-hangfire"));

builder.Services.AddExecutionFlowDispatcher(
    _ => executionFlowStorage,
    options => options.Scan(typeof(SendEmailHandler).Assembly));

var app = builder.Build();

app.MapPost("/api/emails", (string to, string subject, IEventDispatcher dispatcher) =>
{
    var result = dispatcher.Publish(new SendEmailEvent { To = to, Subject = subject });
    return Results.Ok(new { result.JobId, result.Enqueued });
});

app.Run();

public class SendEmailEvent
{
    public string To { get; set; }
    public string Subject { get; set; }
}

public class SendEmailHandler : IHandler<SendEmailEvent>
{
    public Task HandleAsync(FlowContext<SendEmailEvent> context, CancellationToken ct) => Task.CompletedTask;
}
```

Without the `options` argument (`AddExecutionFlowDispatcher(_ => storage)`), the dispatcher publishes events whose handlers aren't scanned in this process.

## Without DI

```csharp
using ExecutionFlow.Abstractions;
using ExecutionFlow.Hangfire;
using Hangfire.SqlServer;

var storage = new SqlServerStorage("Server=localhost;Database=HangfireJobs;Integrated Security=true;TrustServerCertificate=true");

var setup = new HangfireSetup();
setup.Configure(options => options.Scan(typeof(SendEmailHandler).Assembly));

IEventDispatcher dispatcher = setup.BuildDispatcherOnly(storage);

dispatcher.Publish(new SendEmailEvent { To = "user@mail.com", Subject = "Welcome" });
var scheduled = dispatcher.Schedule(new SendEmailEvent { To = "user@mail.com", Subject = "Reminder" }, TimeSpan.FromHours(1));

// Check, cancel or retry jobs in that storage (new in 2.0)
IExecutionManager manager = setup.ExecutionManager;
manager.Cancel(scheduled.JobId);

public class SendEmailEvent
{
    public string To { get; set; }
    public string Subject { get; set; }
}

public class SendEmailHandler : IHandler<SendEmailEvent>
{
    public Task HandleAsync(FlowContext<SendEmailEvent> context, CancellationToken ct) => Task.CompletedTask;
}
```

## Coexisting with an Existing Hangfire Instance

This is the key benefit of the isolated setup. Your application may already use Hangfire for other purposes. The producer-only setup uses its own storage and doesn't register global filters or change `GlobalConfiguration`:

```csharp
using ExecutionFlow.Abstractions;
using ExecutionFlow.Hangfire;
using ExecutionFlow.Hangfire.DependencyInjection;
using Hangfire;
using Hangfire.SqlServer;

var builder = WebApplication.CreateBuilder(args);

// Existing Hangfire setup for other jobs (untouched)
builder.Services.AddHangfire(config => config.UseSqlServerStorage(builder.Configuration.GetConnectionString("main-hangfire")));
builder.Services.AddHangfireServer();

// ExecutionFlow uses a completely separate database
var executionFlowStorage = new SqlServerStorage(builder.Configuration.GetConnectionString("executionflow-hangfire"));
builder.Services.AddExecutionFlowDispatcher(
    _ => executionFlowStorage,
    options => options.Scan(typeof(OrderCreatedHandler).Assembly));

var app = builder.Build();

// Dashboard of the ExecutionFlow storage, with its job names
app.UseHangfireDashboard("/executionflow", new DashboardOptions().UseExecutionFlowJobNames(app.Services), executionFlowStorage);

app.Run();

public class OrderCreatedEvent
{
    public string OrderId { get; set; }
}

public class OrderCreatedHandler : IHandler<OrderCreatedEvent>
{
    public Task HandleAsync(FlowContext<OrderCreatedEvent> context, CancellationToken ct) => Task.CompletedTask;
}
```

The two Hangfire instances (main and ExecutionFlow) are independent. They use different databases and share no state.

## What Gets Registered

| Service | Lifetime |
|---------|----------|
| `IEventDispatcher` | Singleton |
| `IExecutionManager` | Singleton (new in 2.0) |
| `IJobIdGenerator` | Singleton |
| `IHangfireJobName` | Singleton |
| `IExecutionFlowRegistry` | Singleton |

**Not registered** (compared to the full setup):

- `IHangfireDispatcher`
- `IRecurringTrigger`
- Hangfire filters
- Recurring jobs
- State handlers
- Handler types in DI

With the `IExecutionManager` of a producer-only host:

- a job cancelled there fires **no lifecycle hooks** (hooks only run where the full setup is built);
- the deduplication reservation key of a job cancelled there is released on the next publish of that custom ID, not immediately.

> ⚠️ **Changed in 2.0:** use **either** `AddHangfireToExecutionFlow` **or** `AddExecutionFlowDispatcher` in one container. Registering both throws, telling you which one to keep. The full setup also publishes.

## Dashboard Job Names on Producer Hosts

When the producer doesn't register the handlers (they live only in the consumer), event jobs are named after the **event type** (its `[DisplayName]` or full type name), and recurring jobs after the handler type carried in the job arguments. Dashboards hosted on the consumer show the handler's display name as usual. See [Configuration → Job Name Resolution Order](Hangfire-Configuration#job-name-resolution-order).
