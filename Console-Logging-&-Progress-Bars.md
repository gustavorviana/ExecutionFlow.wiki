`context.Log` writes to every registered logger. The `ExecutionFlow.Hangfire.Console` package writes colored lines and progress bars to the Hangfire Dashboard through [Hangfire.Console](https://github.com/pieceofsummer/Hangfire.Console). The `ExecutionFlow.Extensions.Logging` package sends the same messages to `ILogger`.

## Contents

- [Prerequisites](#prerequisites)
- [Setup](#setup)
- [Logging](#logging)
- [Progress Bars](#progress-bars)
- [Custom Console Configuration](#custom-console-configuration)
- [Send Logs to ILogger](#send-logs-to-ilogger)
- [Write a Custom Logger](#write-a-custom-logger)

## Prerequisites

The examples are the `Program.cs` of a project created with `dotnet new web` (implicit usings on), or a `.cs` file added to it:

```bash
dotnet add package ExecutionFlow.Hangfire.DependencyInjection
dotnet add package ExecutionFlow.Hangfire.Console
dotnet add package Hangfire.AspNetCore
dotnet add package Hangfire.SqlServer
```

## Setup

### With DI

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
    .UseConsole());                                    // required by Hangfire.Console

builder.Services.AddHangfireServer();
builder.Services.AddHangfireToExecutionFlow(options =>
{
    options.Scan(typeof(ImportHandler).Assembly);
    options.ConfigureConsole();
});

var app = builder.Build();
app.UseHangfireDashboard();
app.Run();

public class ImportEvent
{
}

public class ImportHandler : IHandler<ImportEvent>
{
    public Task HandleAsync(FlowContext<ImportEvent> context, CancellationToken ct)
    {
        context.Log.Info("Import started");
        return Task.CompletedTask;
    }
}
```

### Without DI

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
    options.Scan(typeof(ImportHandler).Assembly);
    options.ConfigureConsole();
});
setup.ConfigureActivator().Build();

using var server = new BackgroundJobServer();
Console.ReadLine();

public class ImportEvent
{
}

public class ImportHandler : IHandler<ImportEvent>
{
    public Task HandleAsync(FlowContext<ImportEvent> context, CancellationToken ct) => Task.CompletedTask;
}
```

## Logging

Use `context.Log` inside any handler. Each level has its own color in the Hangfire Dashboard.

```csharp
using ExecutionFlow.Abstractions;

public class ImportEvent
{
    public int Total { get; set; }
}

public class ImportHandler : IHandler<ImportEvent>
{
    public Task HandleAsync(FlowContext<ImportEvent> context, CancellationToken ct)
    {
        context.Log.Trace("Starting import process");
        context.Log.Debug("Connecting to data source");
        context.Log.Info("Import of {Total} records started", context.Event.Total);
        context.Log.Info("Processing {0} of {1} items", 1, context.Event.Total);   // numeric placeholders still work
        context.Log.Warning("Some records have missing fields");
        context.Log.Error("Failed to import record {RecordId}: {Error}", 42, "duplicate key");
        context.Log.Critical("Data source unavailable");
        context.Log.Success("Import completed with warnings");
        return Task.CompletedTask;
    }
}
```

### Message Templates

Messages are `ILogger`-style templates: each `{placeholder}`, named or numeric, with optional `,alignment` and `:format`, takes the argument in the same position. `{{` and `}}` are literal braces. The same message reads the same in the console and in `ILogger`.

> ⚠️ **Attention:** pass values that come from outside (event data, request input) as arguments, never inside the message: `context.Log.Info("Order {OrderId}", order.Id)`, not `context.Log.Info($"Order {order.Id}")`. A value inside the message can break the template (a `{` or `}`) or forge log lines (a line break).

Each logger is isolated: one that throws never fails the job, and registering the same logger twice keeps one.

### Log Levels

| Method | Level | Default Color |
|--------|-------|--------------|
| `Trace()` | Verbose diagnostic | DarkGray |
| `Debug()` | Debug diagnostic | Gray |
| `Info()` | General information | White |
| `Warning()` | Potentially harmful | Yellow |
| `Error()` | Error condition | Red |
| `Critical()` | Critical failure | DarkRed |
| `Success()` | Successful operation (counts as `Information` for filtering) | Green |

## Progress Bars

Create progress indicators in the Hangfire Dashboard with `context.CreateProgressBar()` or `context.CreateProgressBar("title")`. Update by percentage (`SetValue(75.5f)`) or by item count (`SetValue(current, total)`), and call `Complete()` to set 100%.

```csharp
using ExecutionFlow.Abstractions;
using ExecutionFlow.Hangfire.Console;

public class BatchEvent
{
    public List<string> Items { get; set; } = new List<string>();
}

public class BatchProcessHandler : IHandler<BatchEvent>
{
    public async Task HandleAsync(FlowContext<BatchEvent> context, CancellationToken ct)
    {
        var items = context.Event.Items;
        var progressBar = context.CreateProgressBar("Processing items");

        for (int i = 0; i < items.Count; i++)
        {
            await Task.Delay(100, ct);            // process items[i]
            progressBar.SetValue(i + 1, items.Count);
        }

        progressBar.Complete();
        context.Log.Success("Processed {Count} items", items.Count);
    }
}
```

## Custom Console Configuration

Customize the minimum level, colors and line format:

```csharp
using ExecutionFlow.Abstractions;
using ExecutionFlow.Hangfire.Console;
using ExecutionFlow.Hangfire.DependencyInjection;
using Hangfire;
using Hangfire.Console;

var builder = WebApplication.CreateBuilder(args);
var connectionString = builder.Configuration.GetConnectionString("hangfire");

builder.Services.AddHangfire(config => config.UseSqlServerStorage(connectionString).UseConsole());
builder.Services.AddHangfireServer();
builder.Services.AddHangfireToExecutionFlow(options =>
{
    options.Scan(typeof(Program).Assembly);
    options.ConfigureConsole(config =>
    {
        config.MinimumLevel = HandlerLogType.Information;   // hide Trace and Debug (default: Trace)
        config.SetColor(HandlerLogType.Success, ConsoleTextColor.Cyan);
        config.SetColor(HandlerLogType.Warning, ConsoleTextColor.Magenta);

        // receives the template and its arguments
        config.Formatter = (level, message, args) =>
            $"[{DateTime.UtcNow:HH:mm:ss}] [{level}] {message} {string.Join(", ", args ?? Array.Empty<object>())}";
    });
});

builder.Build().Run();
```

Without a `Formatter`, a line is `[LEVEL] message` with the template filled. A custom `Formatter` receives the raw template: don't pass it to `string.Format`, which fails on named placeholders.

## Send Logs to ILogger

The `ExecutionFlow.Extensions.Logging` package sends `context.Log` to the application's `ILogger` (Serilog, Application Insights, ...):

```bash
dotnet add package ExecutionFlow.Extensions.Logging
```

```csharp
using ExecutionFlow.Extensions.Logging;
using ExecutionFlow.Hangfire.Console;
using ExecutionFlow.Hangfire.DependencyInjection;
using Hangfire;
using Hangfire.Console;

var builder = WebApplication.CreateBuilder(args);
var connectionString = builder.Configuration.GetConnectionString("hangfire");

builder.Services.AddHangfire(config => config.UseSqlServerStorage(connectionString).UseConsole());
builder.Services.AddHangfireServer();
builder.Services.AddHangfireToExecutionFlow(options =>
{
    options.Scan(typeof(Program).Assembly);
    options.ConfigureConsole();      // optional: both work together
    options.AddMicrosoftLogging();
});

builder.Build().Run();
```

The category is the handler type, the scope carries `JobId` and `AttemptNumber`, template properties stay structured, and `Success` maps to `Information`. It also works with the [local host](Local-Hosting) (`AddExecutionFlowHosting`).

## Write a Custom Logger

Implement `IExecutionLoggerFactory`, or `IExecutionLoggerContextFactory` when you need the job and handler facts, and register it with `options.AddLogger<T>()`. Return `null` to skip an execution. A factory that throws is skipped, so logging never prevents a job from running.

```csharp
using ExecutionFlow.Abstractions;
using ExecutionFlow.Hangfire.DependencyInjection;
using Hangfire;

var builder = WebApplication.CreateBuilder(args);
var connectionString = builder.Configuration.GetConnectionString("hangfire");

builder.Services.AddHangfire(config => config.UseSqlServerStorage(connectionString));
builder.Services.AddHangfireServer();
builder.Services.AddHangfireToExecutionFlow(options =>
{
    options.Scan(typeof(Program).Assembly);
    options.AddLogger<AuditLoggerFactory>();
});

builder.Build().Run();

public class AuditLoggerFactory : IExecutionLoggerContextFactory
{
    public IExecutionLogger CreateLogger(ExecutionLoggerContext context)
    {
        if (context.HandlerType?.Namespace?.EndsWith(".Audit") != true)
            return null;   // skip this execution

        return new AuditLogger(context.JobId, context.AttemptNumber);
    }

    // Used only by callers that pass just the parameters
    public IExecutionLogger CreateLogger(FlowParameters parameters) => null;
}

public class AuditLogger : IExecutionLogger
{
    private readonly string _jobId;
    private readonly int _attempt;

    public AuditLogger(string jobId, int attempt)
    {
        _jobId = jobId;
        _attempt = attempt;
    }

    public void Log(HandlerLogType level, string message, params object[] args)
    {
        // message is a template ("Order {OrderId}"); args are its values in order
        Console.WriteLine($"[{_jobId}#{_attempt}] [{level}] {message} | {string.Join(", ", args)}");
    }
}
```

| `ExecutionLoggerContext` property | Description |
|---|---|
| `Parameters` | The execution's `FlowParameters` |
| `JobId` | The job ID (`null` outside Hangfire) |
| `AttemptNumber` | 1 for the first run |
| `HandlerType` | The handler type |
| `EventType` | The event type; `null` for recurring handlers |
