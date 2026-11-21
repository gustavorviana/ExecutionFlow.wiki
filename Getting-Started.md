In this tutorial we'll build a small web app that runs background jobs with ExecutionFlow and Hangfire: first a job published from an endpoint, then a recurring job, and then one recurring job that waits for another. We'll run the handlers on the Hangfire provider with its in-memory storage, so nothing needs to be installed besides the .NET SDK. The handlers themselves only use the core `ExecutionFlow` types, so the same classes run on other providers (see [Architecture and Providers](Architecture-and-Providers)).

## Prerequisites

- .NET 8 SDK or later.

## Step 1: Create the project

```bash
dotnet new web -n FirstFlow
cd FirstFlow
dotnet add package ExecutionFlow.Hangfire.DependencyInjection
dotnet add package Hangfire.AspNetCore
dotnet add package Hangfire.InMemory
```

## Step 2: Run your first job

Replace the content of `Program.cs`:

```csharp
using ExecutionFlow.Abstractions;
using ExecutionFlow.Hangfire;
using ExecutionFlow.Hangfire.DependencyInjection;
using Hangfire;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddHangfire(config => config.UseInMemoryStorage());
builder.Services.AddHangfireServer();
builder.Services.AddHangfireToExecutionFlow(options => options.Scan(typeof(Program).Assembly));

var app = builder.Build();

app.UseHangfireDashboard("/hangfire", new DashboardOptions().UseExecutionFlowJobNames(app.Services));

app.MapPost("/greet/{name}", (string name, IEventDispatcher dispatcher) =>
{
    var result = dispatcher.Publish(new GreetEvent { Name = name });
    return Results.Ok(new { result.JobId });
});

app.Run();

public class GreetEvent
{
    public string Name { get; set; }
}

public class GreetHandler : IHandler<GreetEvent>
{
    private readonly ILogger<GreetHandler> _logger;

    public GreetHandler(ILogger<GreetHandler> logger) => _logger = logger;

    public Task HandleAsync(FlowContext<GreetEvent> context, CancellationToken ct)
    {
        _logger.LogInformation("Hello, {Name}! (job {JobId})", context.Event.Name, context.JobId);
        return Task.CompletedTask;
    }
}
```

Run the app and call the endpoint from another terminal (use the port `dotnet run` prints):

```bash
dotnet run
curl -X POST http://localhost:5000/greet/Ana
```

The endpoint answers right away with the job ID, and the app's console shows the job running in the background:

```text
info: GreetHandler[0]
      Hello, Ana! (job 1)
```

Open `http://localhost:5000/hangfire` and look at **Jobs → Succeeded**: the job is there, named after `GreetHandler`.

## Step 3: Add a recurring job

Add a handler that runs every 15 seconds. A recurring handler implements `IHandler` (no event) and has a schedule. Replace `Program.cs`:

```csharp
using ExecutionFlow.Abstractions;
using ExecutionFlow.Attributes;
using ExecutionFlow.Hangfire;
using ExecutionFlow.Hangfire.DependencyInjection;
using Hangfire;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddHangfire(config => config.UseInMemoryStorage());
builder.Services.AddHangfireServer();
builder.Services.AddHangfireToExecutionFlow(options => options.Scan(typeof(Program).Assembly));

var app = builder.Build();

app.UseHangfireDashboard("/hangfire", new DashboardOptions().UseExecutionFlowJobNames(app.Services));

app.Run();

[RecurringInterval("00:00:15")]
public class ClockHandler : IHandler
{
    private readonly ILogger<ClockHandler> _logger;

    public ClockHandler(ILogger<ClockHandler> logger) => _logger = logger;

    public Task HandleAsync(FlowContext context, CancellationToken ct)
    {
        _logger.LogInformation("Tick at {Time:HH:mm:ss}", DateTime.Now);
        return Task.CompletedTask;
    }
}
```

Run it again. Every 15 seconds a new line appears (15 seconds is also how often Hangfire checks recurring jobs, its minimum by default):

```text
info: ClockHandler[0]
      Tick at 10:55:54
info: ClockHandler[0]
      Tick at 10:56:09
```

The dashboard's **Recurring Jobs** page lists `ClockHandler`, with a **Trigger now** button.

## Step 4: Make one job wait for another

Now we'll have two recurring jobs, where `ReportHandler` must only run after `ImportHandler` finished. We declare that in an execution plan. Replace `Program.cs`:

```csharp
using ExecutionFlow.Abstractions;
using ExecutionFlow.Attributes;
using ExecutionFlow.Hangfire;
using ExecutionFlow.Hangfire.DependencyInjection;
using Hangfire;

var builder = WebApplication.CreateBuilder(args);

var planner = new ExecutionPlanner();
planner.Add<ImportHandler>();
planner.Add<ReportHandler>().DependsOn<ImportHandler>();

builder.Services.AddHangfire(config => config.UseInMemoryStorage());
builder.Services.AddHangfireServer();
builder.Services.AddHangfireToExecutionFlow(options => options.UsePlan(planner.Build()));

var app = builder.Build();

app.UseHangfireDashboard("/hangfire", new DashboardOptions().UseExecutionFlowJobNames(app.Services));

app.Run();

[RecurringInterval("00:00:30")]
public class ImportHandler : IHandler
{
    private readonly ILogger<ImportHandler> _logger;

    public ImportHandler(ILogger<ImportHandler> logger) => _logger = logger;

    public async Task HandleAsync(FlowContext context, CancellationToken ct)
    {
        _logger.LogInformation("Importing...");
        await Task.Delay(TimeSpan.FromSeconds(3), ct);
        _logger.LogInformation("Import finished");
    }
}

public class ReportHandler : IHandler   // no schedule: the plan triggers it
{
    private readonly ILogger<ReportHandler> _logger;

    public ReportHandler(ILogger<ReportHandler> logger) => _logger = logger;

    public Task HandleAsync(FlowContext context, CancellationToken ct)
    {
        _logger.LogInformation("Building the report from fresh data");
        return Task.CompletedTask;
    }
}
```

Run it. Every 30 seconds the import runs, and the report always comes right after it:

```text
info: ImportHandler[0]
      Importing...
info: ImportHandler[0]
      Import finished
info: ReportHandler[0]
      Building the report from fresh data
```

If the import throws, the report doesn't run for that cycle.

## What we built

We published a job from an endpoint, scheduled a recurring job, and chained two jobs with an execution plan. Our handlers only use the core `ExecutionFlow` types; the provider (Hangfire here) is configured in one place, in `Program.cs`.

Next:

- Use a persistent storage such as SQL Server for production (`Hangfire.SqlServer`): see [Hangfire Configuration](Hangfire-Configuration).
- Split publishing and processing into two apps: [Hangfire Consumer Setup](Hangfire-Consumer-Setup).
- Learn more about [Dispatching Events](Dispatching-Events), [Recurring Jobs](Recurring-Jobs) and the [Execution Plan](Execution-Plan).
- Run the same recurring handlers on another provider, without storage: [Local Hosting](Local-Hosting).
