**Hangfire provider.** A consumer runs a Hangfire server that processes jobs enqueued by a separate producer service. The consumer registers all handlers and starts the background job server.

## Prerequisites

The examples are the `Program.cs` of a project created with `dotnet new web` (implicit usings on):

```bash
dotnet add package ExecutionFlow.Hangfire.DependencyInjection
dotnet add package ExecutionFlow.Hangfire.Console
dotnet add package Hangfire.AspNetCore
dotnet add package Hangfire.SqlServer
```

## With DI (ASP.NET Core)

The consumer below also has lifecycle hooks, recurring jobs and the dashboard:

```csharp
using System.ComponentModel;
using ExecutionFlow.Abstractions;
using ExecutionFlow.Abstractions.Events;
using ExecutionFlow.Attributes;
using ExecutionFlow.Hangfire;
using ExecutionFlow.Hangfire.Console;
using ExecutionFlow.Hangfire.DependencyInjection;
using Hangfire;
using Hangfire.Console;

var builder = WebApplication.CreateBuilder(args);
var connectionString = builder.Configuration.GetConnectionString("hangfire");

builder.Services.AddHangfire(config => config
    .UseSqlServerStorage(connectionString)
    .UseConsole());
builder.Services.AddHangfireServer();

builder.Services.AddHangfireToExecutionFlow(options =>
{
    options.Scan(typeof(SendEmailHandler).Assembly);
    options.ConfigureConsole();
    options.RemoveOrphanRecurringJobs = true;
    options.AddStateHandler<FailureAlertHandler>();
    options.GetPlanOf<ManualOnlyHandler>().Enabled(false);   // runs only when triggered
});

var app = builder.Build();

// Optional: the Hangfire Dashboard with ExecutionFlow job names
app.UseHangfireDashboard("/hangfire", new DashboardOptions().UseExecutionFlowJobNames(app.Services));

app.Run();

// Event handler: processes events published by the producer
public class SendEmailEvent
{
    public string To { get; set; }
    public string Subject { get; set; }
}

public class SendEmailHandler : IHandler<SendEmailEvent>
{
    public Task HandleAsync(FlowContext<SendEmailEvent> context, CancellationToken ct)
    {
        context.Log.Info("Sending {Subject} to {To}", context.Event.Subject, context.Event.To);
        return Task.CompletedTask;
    }
}

// Lifecycle hook: alerts on final failures
public class FailureAlertHandler : IOnFailed
{
    private readonly ILogger<FailureAlertHandler> _logger;

    public FailureAlertHandler(ILogger<FailureAlertHandler> logger)
    {
        _logger = logger;
    }

    public void OnFailed(ExecutionFailedEvent e)
    {
        _logger.LogError(e.Exception, "Job {JobId} ({Handler}) failed after {Duration}s",
            e.JobId, e.HandlerType.Name, e.Duration.TotalSeconds);
    }
}

// Recurring: every minute
[Recurring("* * * * *")]
[DisplayName("Heartbeat")]
public class HeartbeatHandler : IHandler
{
    public Task HandleAsync(FlowContext context, CancellationToken ct)
    {
        context.Log.Info("Heartbeat at {Now:O}", DateTime.UtcNow);
        return Task.CompletedTask;
    }
}

// Recurring: every 5 minutes, with a progress bar
[Recurring("*/5 * * * *")]
[DisplayName("Data Sync")]
public class DataSyncHandler : IHandler
{
    public async Task HandleAsync(FlowContext context, CancellationToken ct)
    {
        var progress = context.CreateProgressBar("Syncing");

        for (int i = 1; i <= 10; i++)
        {
            await Task.Delay(500, ct);
            progress.SetValue(i, 10);
            context.Log.Info("Synced batch {Batch}/10", i);
        }

        progress.Complete();
        context.Log.Success("Sync complete");
    }
}

// Recurring, disabled: must be triggered with IRecurringTrigger
[Recurring("* * * * *")]
[DisplayName("Manual Only")]
public class ManualOnlyHandler : IHandler
{
    public Task HandleAsync(FlowContext context, CancellationToken ct)
    {
        context.Log.Warning("Manual handler triggered");
        return Task.CompletedTask;
    }
}
```

## Without DI

```csharp
using ExecutionFlow.Abstractions;
using ExecutionFlow.Hangfire;
using ExecutionFlow.Hangfire.Console;
using Hangfire;
using Hangfire.Console;

var connectionString = "Server=localhost;Database=Hangfire;Integrated Security=true;TrustServerCertificate=true";

GlobalConfiguration.Configuration
    .UseSqlServerStorage(connectionString)
    .UseConsole();

var setup = new HangfireSetup();
setup.Configure(options =>
{
    options.Scan(typeof(SendEmailHandler).Assembly);
    options.ConfigureConsole();
    options.RemoveOrphanRecurringJobs = true;
});
setup.ConfigureActivator().Build();

using var server = new BackgroundJobServer();

Console.WriteLine("Consumer started. Press Enter to stop.");
Console.ReadLine();

public class SendEmailEvent
{
    public string To { get; set; }
}

public class SendEmailHandler : IHandler<SendEmailEvent>
{
    public Task HandleAsync(FlowContext<SendEmailEvent> context, CancellationToken ct) => Task.CompletedTask;
}
```

## Apps Without a Generic Host

With DI, ExecutionFlow is built when the dispatcher is first resolved. Apps running a generic host (`Host.CreateApplicationBuilder`, ASP.NET Core) get that at startup automatically. Apps without a host must call `StartExecutionFlow()` after building the provider:

```csharp
using ExecutionFlow.Abstractions;
using ExecutionFlow.Hangfire.DependencyInjection;
using Hangfire;

var connectionString = "Server=localhost;Database=Hangfire;Integrated Security=true;TrustServerCertificate=true";

var services = new ServiceCollection();
services.AddHangfire(config => config.UseSqlServerStorage(connectionString));
services.AddHangfireToExecutionFlow(options => options.Scan(typeof(SendEmailHandler).Assembly));

using var provider = services.BuildServiceProvider();
provider.StartExecutionFlow();   // registers Hangfire filters and recurring jobs now

using var server = new BackgroundJobServer(new BackgroundJobServerOptions(), provider.GetRequiredService<JobStorage>());
Console.ReadLine();

public class SendEmailEvent
{
    public string To { get; set; }
}

public class SendEmailHandler : IHandler<SendEmailEvent>
{
    public Task HandleAsync(FlowContext<SendEmailEvent> context, CancellationToken ct) => Task.CompletedTask;
}
```

## Producer + Consumer Architecture

A typical deployment has two services sharing the same Hangfire storage. The event and handler classes live in a shared project referenced by both (see [Configuration → Recommended Project Layout](Hangfire-Configuration#recommended-project-layout)).

**Producer** (Web API):

```csharp
using ExecutionFlow.Abstractions;
using ExecutionFlow.Hangfire.DependencyInjection;
using Hangfire;

var builder = WebApplication.CreateBuilder(args);
var connectionString = builder.Configuration.GetConnectionString("hangfire");

builder.Services.AddHangfire(config => config.UseSqlServerStorage(connectionString));

// Producer only: no server, no recurring jobs
builder.Services.AddExecutionFlowDispatcher(options => options.Scan(typeof(OrderCreatedHandler).Assembly));

var app = builder.Build();

app.MapPost("/api/orders", (decimal total, IEventDispatcher dispatcher) =>
{
    var result = dispatcher.Publish(new OrderCreatedEvent { OrderId = Guid.NewGuid().ToString(), Total = total });
    return Results.Ok(new { result.JobId, result.Enqueued });
});

app.Run();

// Shared project
public class OrderCreatedEvent
{
    public string OrderId { get; set; }
    public decimal Total { get; set; }
}

public class OrderCreatedHandler : IHandler<OrderCreatedEvent>
{
    public Task HandleAsync(FlowContext<OrderCreatedEvent> context, CancellationToken ct)
    {
        context.Log.Info("Order {OrderId} created", context.Event.OrderId);
        return Task.CompletedTask;
    }
}
```

**Consumer** (Worker):

```csharp
using ExecutionFlow.Abstractions;
using ExecutionFlow.Hangfire.Console;
using ExecutionFlow.Hangfire.DependencyInjection;
using Hangfire;
using Hangfire.Console;

var builder = WebApplication.CreateBuilder(args);
var connectionString = builder.Configuration.GetConnectionString("hangfire");

builder.Services.AddHangfire(config => config
    .UseSqlServerStorage(connectionString)
    .UseConsole());
builder.Services.AddHangfireServer();
builder.Services.AddHangfireToExecutionFlow(options =>
{
    options.Scan(typeof(OrderCreatedHandler).Assembly);
    options.ConfigureConsole();
});

builder.Build().Run();

// Shared project
public class OrderCreatedEvent
{
    public string OrderId { get; set; }
    public decimal Total { get; set; }
}

public class OrderCreatedHandler : IHandler<OrderCreatedEvent>
{
    public Task HandleAsync(FlowContext<OrderCreatedEvent> context, CancellationToken ct)
    {
        context.Log.Info("Order {OrderId} created", context.Event.OrderId);
        return Task.CompletedTask;
    }
}
```

Both services connect to the same SQL Server database. The producer enqueues jobs, and the consumer processes them.

> ⚠️ **Attention:** use **either** `AddHangfireToExecutionFlow` **or** `AddExecutionFlowDispatcher` in one container. Registering both throws. The full setup also publishes, so a consumer that publishes needs nothing else.
