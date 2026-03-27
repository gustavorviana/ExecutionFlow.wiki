The `ExecutionFlow.Hangfire.Console` package integrates with [Hangfire.Console](https://github.com/pieceofsummer/Hangfire.Console) to provide colored log output and progress bars in the Hangfire Dashboard.

## Setup

### With DI

```csharp
using ExecutionFlow.Hangfire.DependencyInjection;
using Hangfire;
using Hangfire.Console;

builder.Services.AddHangfire(config =>
    config
        .UseSqlServerStorage(connectionString)
        .UseConsole());

builder.Services.AddHangfireServer();

builder.Services.AddHangfireToExecutionFlow(options =>
{
    options.Scan(typeof(MyHandler).Assembly);
    options.ConfigureConsole();
});
```

### Without DI

```csharp
using ExecutionFlow.Hangfire;
using Hangfire;
using Hangfire.Console;

GlobalConfiguration.Configuration
    .UseSqlServerStorage(connectionString)
    .UseConsole();

var setup = new HangfireSetup();
setup.Configure(options =>
{
    options.Scan(typeof(MyHandler).Assembly);
    options.ConfigureConsole();
});
setup.ConfigureActivator().Build();

using var server = new BackgroundJobServer();
```

## Logging

Use `context.Log` inside any handler. Each log level appears with a different color in the Hangfire Dashboard.

```csharp
using ExecutionFlow.Abstractions;

public class ImportHandler : IHandler<ImportEvent>
{
    public async Task HandleAsync(FlowContext<ImportEvent> context, CancellationToken ct)
    {
        context.Log.Trace("Starting import process");
        context.Log.Debug("Connecting to data source");
        context.Log.Info("Import started");
        context.Log.Warning("Some records have missing fields");
        context.Log.Error("Failed to import record #42");
        context.Log.Success("Import completed with warnings");
    }
}
```

### String Formatting

All log methods support `string.Format`-style arguments:

```csharp
context.Log.Info("Processing {0} of {1} items", current, total);
context.Log.Error("Failed to process item {0}: {1}", itemId, errorMessage);
```

### Logging Objects

Pass any object and its `ToString()` will be used:

```csharp
context.Log.Info(result);
context.Log.Error(exception);
```

### Log Levels

| Method | Level | Default Color |
|--------|-------|--------------|
| `Trace()` | Verbose diagnostic | Gray |
| `Debug()` | Debug diagnostic | Gray |
| `Info()` | General information | White |
| `Warning()` | Potentially harmful | Yellow |
| `Error()` | Error condition | Red |
| `Critical()` | Critical failure | Red |
| `Success()` | Successful operation | Green |

## Progress Bars

Create visual progress indicators in the Hangfire Dashboard.

```csharp
using ExecutionFlow.Abstractions;
using ExecutionFlow.Hangfire.Console;

public class BatchProcessHandler : IHandler<BatchEvent>
{
    public async Task HandleAsync(FlowContext<BatchEvent> context, CancellationToken ct)
    {
        var items = context.Event.Items;
        var progressBar = context.CreateProgressBar("Processing items");

        for (int i = 0; i < items.Count; i++)
        {
            await ProcessItem(items[i], ct);

            // Update by current item and total
            progressBar.SetValue(i + 1, items.Count);
        }

        progressBar.Complete();
        context.Log.Success($"Processed {items.Count} items");
    }
}
```

### Progress Bar Methods

```csharp
// Create with title
var bar = context.CreateProgressBar("My Progress");

// Create without title
var bar = context.CreateProgressBar();

// Update by percentage (0-100)
bar.SetValue(75.5f);

// Update by item count (calculates percentage automatically)
bar.SetValue(currentItem, totalItems);

// Mark as complete (sets to 100%)
bar.Complete();
```

## Custom Console Configuration

Customize colors and log formatting:

```csharp
using ExecutionFlow.Hangfire;
using ExecutionFlow.Hangfire.Console;
using Hangfire.Console;

options.ConfigureConsole(config =>
{
    // Custom colors
    config.SetColor(HandlerLogType.Success, ConsoleTextColor.Cyan);
    config.SetColor(HandlerLogType.Warning, ConsoleTextColor.Magenta);

    // Custom formatter
    config.Formatter = (level, message, args) =>
    {
        var formatted = args != null && args.Length > 0
            ? string.Format(message, args)
            : message;
        return $"[{DateTime.UtcNow:HH:mm:ss}] [{level}] {formatted}";
    };
});
```
