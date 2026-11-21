The `ExecutionFlow.Hangfire.Console` package is a logger for the **Hangfire provider**: it writes `context.Log` as colored lines in the Hangfire Dashboard, through [Hangfire.Console](https://github.com/pieceofsummer/Hangfire.Console), and adds progress bars. For logging in general (templates, levels, `ILogger`, custom loggers), see [Logging](Logging).

## Contents

- [Prerequisites](#prerequisites)
- [Setup](#setup)
- [Progress Bars](#progress-bars)
- [Custom Console Configuration](#custom-console-configuration)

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

## Progress Bars

`context.CreateProgressBar()` only exists in the Hangfire Console package: a handler that uses it depends on `ExecutionFlow.Hangfire.Console`. Create progress indicators in the Hangfire Dashboard with `context.CreateProgressBar()` or `context.CreateProgressBar("title")`. Update by percentage (`SetValue(75.5f)`) or by item count (`SetValue(current, total)`), and call `Complete()` to set 100%.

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

