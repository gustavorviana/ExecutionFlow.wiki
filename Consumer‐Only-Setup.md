A consumer-only setup runs a Hangfire server that processes jobs enqueued by a separate producer service. The consumer registers all handlers and starts the background job server.

## With DI (ASP.NET Core)

```csharp
using ExecutionFlow.Hangfire;
using ExecutionFlow.Hangfire.DependencyInjection;
using Hangfire;
using Hangfire.Console;

var builder = WebApplication.CreateBuilder(args);

var connectionString = builder.Configuration.GetConnectionString("hangfire")!;

// Configure Hangfire with storage and console
builder.Services.AddHangfire(config =>
    config
        .UseSqlServerStorage(connectionString)
        .UseConsole());

// Register the Hangfire background job server
builder.Services.AddHangfireServer();

// Register ExecutionFlow handlers
builder.Services.AddHangfireToExecutionFlow(options =>
{
    options.Scan(typeof(SendEmailHandler).Assembly);
    options.ConfigureConsole();
    options.RemoveOrphanRecurringJobs = true;
});

var app = builder.Build();

// Optional: expose the Hangfire Dashboard
app.UseHangfireDashboard("/hangfire", options: new DashboardOptions
{
    DisplayNameFunc = (context, job) =>
        app.Services.GetRequiredService<IHangfireJobName>().GetName(job),
});

app.Run();
```

## Without DI

```csharp
using ExecutionFlow.Hangfire;
using Hangfire;
using Hangfire.Console;

GlobalConfiguration.Configuration
    .UseSqlServerStorage("Server=myserver;Database=HangfireJobs;...")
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

Console.WriteLine("Consumer started. Press Ctrl+C to stop.");
Console.ReadLine();
```

## Consumer with Lifecycle Hooks

Monitor job execution and react to failures:

```csharp
using ExecutionFlow.Abstractions;
using ExecutionFlow.Abstractions.Events;
using ExecutionFlow.Hangfire;
using ExecutionFlow.Hangfire.DependencyInjection;
using Hangfire;
using Hangfire.Console;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddHangfire(config =>
    config
        .UseSqlServerStorage(connectionString)
        .UseConsole());

builder.Services.AddHangfireServer();

builder.Services.AddHangfireToExecutionFlow(options =>
{
    options.Scan(typeof(SendEmailHandler).Assembly);
    options.ConfigureConsole();
    options.AddStateHandler<FailureAlertHandler>();
});

var app = builder.Build();
app.Run();

// State handler that alerts on failures
public class FailureAlertHandler : IOnFailed
{
    private readonly ILogger<FailureAlertHandler> _logger;

    public FailureAlertHandler(ILogger<FailureAlertHandler> logger)
    {
        _logger = logger;
    }

    public void OnFailed(ExecutionFailedEvent e)
    {
        _logger.LogError(e.Exception,
            "Job {JobId} ({Handler}) failed after {Duration}s",
            e.JobId, e.HandlerType.Name, e.Duration.TotalSeconds);
    }
}
```

## Consumer with Recurring Jobs

Register recurring jobs that run on a schedule:

```csharp
using System.ComponentModel;
using ExecutionFlow.Abstractions;
using ExecutionFlow.Attributes;
using ExecutionFlow.Hangfire;
using ExecutionFlow.Hangfire.Console;
using ExecutionFlow.Hangfire.DependencyInjection;
using Hangfire;
using Hangfire.Console;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddHangfire(config =>
    config
        .UseSqlServerStorage(connectionString)
        .UseConsole());

builder.Services.AddHangfireServer();

builder.Services.AddHangfireToExecutionFlow(options =>
{
    options.Scan(typeof(HeartbeatHandler).Assembly);
    options.ConfigureConsole();
    options.SetJobAutoRun<ManualOnlyHandler>(false);
});

var app = builder.Build();
app.Run();

// Runs every minute
[Recurring("* * * * *")]
[DisplayName("Heartbeat")]
public class HeartbeatHandler : IHandler
{
    public async Task HandleAsync(FlowContext context, CancellationToken ct)
    {
        context.Log.Info($"Heartbeat at {DateTime.UtcNow:O}");
    }
}

// Runs every 5 minutes with progress bar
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
            context.Log.Info($"Synced batch {i}/10");
        }

        progress.Complete();
        context.Log.Success("Sync complete");
    }
}

// Disabled auto-run - must be triggered manually
[Recurring("* * * * *")]
[DisplayName("Manual Only")]
public class ManualOnlyHandler : IHandler
{
    public async Task HandleAsync(FlowContext context, CancellationToken ct)
    {
        context.Log.Warning("Manual handler triggered");
    }
}
```

## Producer + Consumer Architecture

A typical deployment has two separate services sharing the same Hangfire storage:

**Producer** (Web API):
```csharp
// Program.cs - Producer
using ExecutionFlow.Abstractions;
using ExecutionFlow.Hangfire.DependencyInjection;
using Hangfire;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddHangfire(config =>
    config.UseSqlServerStorage(connectionString));

// Producer only - no server, no recurring jobs
builder.Services.AddExecutionFlowDispatcher();

var app = builder.Build();

app.MapPost("/api/orders", (OrderRequest req, IEventDispatcher dispatcher) =>
{
    var result = dispatcher.Publish(new OrderCreatedEvent
    {
        OrderId = Guid.NewGuid().ToString(),
        Total = req.Total
    });

    return Results.Ok(new { result.JobId, result.Enqueued });
});

app.Run();
```

**Consumer** (Worker):
```csharp
// Program.cs - Consumer
using ExecutionFlow.Hangfire;
using ExecutionFlow.Hangfire.DependencyInjection;
using Hangfire;
using Hangfire.Console;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddHangfire(config =>
    config
        .UseSqlServerStorage(connectionString)
        .UseConsole());

builder.Services.AddHangfireServer();

builder.Services.AddHangfireToExecutionFlow(options =>
{
    options.Scan(typeof(OrderCreatedHandler).Assembly);
    options.ConfigureConsole();
    options.AddStateHandler<FailureAlertHandler>();
});

var app = builder.Build();
app.Run();
```

Both services connect to the same SQL Server database. The producer enqueues jobs, and the consumer processes them.
