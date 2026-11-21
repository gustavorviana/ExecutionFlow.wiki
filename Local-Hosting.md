`ExecutionFlow.Hosting` is a provider that runs recurring handlers (`IHandler`) inside the .NET Generic Host, without storage: a Windows service, a console app, or a one-off run. It reads the same core declarations as every provider: handlers, schedules and [execution plans](Execution-Plan) don't change when you switch to it.

## Contents

- [Prerequisites](#prerequisites)
- [Run recurring handlers in your app](#run-recurring-handlers-in-your-app)
- [Control intervals and overlapping runs](#control-intervals-and-overlapping-runs)
- [Run every handler once and exit](#run-every-handler-once-and-exit)
- [Reference](#reference)
- [Troubleshooting](#troubleshooting)
- [How it works](#how-it-works)

## Prerequisites

The examples are the `Program.cs` of a console project (implicit usings on):

```bash
dotnet new console
dotnet add package ExecutionFlow.Hosting
dotnet add package Microsoft.Extensions.Hosting
```

## Run recurring handlers in your app

```csharp
using ExecutionFlow.Abstractions;
using ExecutionFlow.Attributes;
using ExecutionFlow.Hosting;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;

var builder = Host.CreateApplicationBuilder(args);

builder.Services.AddExecutionFlowHosting(options =>
{
    options.Scan(typeof(PulseHandler).Assembly);
    options.MaxConcurrency = 4;   // default: Environment.ProcessorCount
});

builder.Build().Run();

[RecurringInterval("00:00:05")]          // every 5 seconds, counted from the host start
public class PulseHandler : IHandler
{
    public Task HandleAsync(FlowContext context, CancellationToken ct)
    {
        context.Log.Info("pulse");
        return Task.CompletedTask;
    }
}

[Recurring("*/10 * * * * *")]            // 6-field cron: every 10 seconds
public class TickHandler : IHandler
{
    public Task HandleAsync(FlowContext context, CancellationToken ct) => Task.CompletedTask;
}
```

At startup, the host logs one line per handler saying whether it was scheduled and, if not, why. The first run is at the first occurrence after the host starts, never at startup. Event handlers (`IHandler<TEvent>`) found by `Scan` are ignored by this provider.

`context.Log` reaches `ILogger` with [`AddMicrosoftLogging()`](Logging#send-logs-to-ilogger).

## Control intervals and overlapping runs

- By default an interval runs on a fixed cadence from the host start. `IntervalFromEnd` waits the interval after each run ends instead.
- Runs of the same handler may overlap by default. `[NoOverlap(seconds)]` or `NoOverlap(...)` makes a new run wait for the running one up to the timeout, then fail with an error log. `SkipWhenOverlapping` skips the occurrence instead.
- Each skipped occurrence is logged at `Information`. With intervals of seconds that can be one line per second; `LogSkippedOccurrences = false` turns these lines off. Errors, warnings and the startup report are still logged.

Each setting exists as a global option and as a per-handler extension on `GetPlanOf<T>()` or the execution plan:

```csharp
using ExecutionFlow.Abstractions;
using ExecutionFlow.Attributes;
using ExecutionFlow.Hosting;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;

var builder = Host.CreateApplicationBuilder(args);

builder.Services.AddExecutionFlowHosting(options =>
{
    options.Scan(typeof(ExportHandler).Assembly);

    options.IntervalFromEnd = true;          // every handler: count from the end of the previous run
    options.LogSkippedOccurrences = false;   // every handler: don't log skipped occurrences

    options.GetPlanOf<ExportHandler>()
           .SkipWhenOverlapping()            // this handler: skip while the previous run is going
           .IntervalFromEnd(false);          // this handler: back to the fixed cadence
});

builder.Build().Run();

[RecurringInterval("00:00:02")]
public class ExportHandler : IHandler
{
    public async Task HandleAsync(FlowContext context, CancellationToken ct)
    {
        await Task.Delay(TimeSpan.FromSeconds(5), ct);   // longer than the interval: occurrences are skipped
    }
}

[RecurringInterval("00:00:30"), NoOverlap(60)]
public class CleanupHandler : IHandler
{
    public Task HandleAsync(FlowContext context, CancellationToken ct) => Task.CompletedTask;
}
```

## Run every handler once and exit

With `RunOnce = true`, every enabled handler runs once, in plan order (handlers outside the plan after it, in registration order), then the application stops. The exit code is 1 when any handler failed.

```csharp
using ExecutionFlow.Abstractions;
using ExecutionFlow.Attributes;
using ExecutionFlow.Hosting;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;

var builder = Host.CreateApplicationBuilder(args);

builder.Services.AddExecutionFlowHosting(options =>
{
    options.Scan(typeof(NightlyImportHandler).Assembly);
    options.RunOnce = true;
});

await builder.Build().RunAsync();
// Exit code 1 when any handler failed, 0 otherwise.

[Recurring("0 2 * * *")]
public class NightlyImportHandler : IHandler
{
    public Task HandleAsync(FlowContext context, CancellationToken ct)
    {
        context.Log.Info("Importing");
        return Task.CompletedTask;
    }
}
```

`IExecutionPlanRunner.RunOnceAsync` does the same on demand, without stopping the application:

```csharp
using ExecutionFlow.Abstractions;
using ExecutionFlow.Attributes;
using ExecutionFlow.Hosting;
using ExecutionFlow.Hosting.Abstractions;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;

var builder = Host.CreateApplicationBuilder(args);
builder.Services.AddExecutionFlowHosting(options => options.Scan(typeof(NightlyImportHandler).Assembly));

using var host = builder.Build();
await host.StartAsync();

var runner = host.Services.GetRequiredService<IExecutionPlanRunner>();
RunOnceResult result = await runner.RunOnceAsync(CancellationToken.None);

foreach (var outcome in result.Outcomes)
    Console.WriteLine(outcome);
Console.WriteLine(result.HasFailures ? "Some handler failed" : "All handlers succeeded");

await host.StopAsync();

[Recurring("0 2 * * *")]
public class NightlyImportHandler : IHandler
{
    public Task HandleAsync(FlowContext context, CancellationToken ct) => Task.CompletedTask;
}
```

## Reference

### `AddExecutionFlowHosting(Action<HostingOptions>)`

Registers the provider in an `IServiceCollection`. `HostingOptions` inherits `Scan`, `Add`, `UsePlan`, `UsePlanFromAssembly`, `GetPlanOf<T>()`, `AddLogger` and `OnTypeLoadFailure` from `ExecutionFlowOptions`.

### `HostingOptions`

| Option | Type | Default | Description |
|---|---|---|---|
| `GlobalRecurringAutoRun` | `bool` | `true` | Default for handlers not configured with `Enabled(...)` |
| `RecurringTimeZone` | `string` | `null` (UTC) | Default time zone for crons |
| `MaxConcurrency` | `int` | `Environment.ProcessorCount` | Maximum handlers running at the same time |
| `RunOnce` | `bool` | `false` | Run every enabled handler once, then stop |
| `IntervalFromEnd` | `bool` | `false` | Count intervals from the end of the previous run |
| `SkipWhenOverlapping` | `bool` | `false` | Skip an occurrence while the previous run is going |
| `LogSkippedOccurrences` | `bool` | `true` | Log each skipped occurrence at `Information` |
| `TimeProvider` | `TimeProvider` | system | Clock used by the scheduler (tests) |

### Per-handler extensions (`HandlerBuilder<T>`)

| Method | Option it overrides |
|---|---|
| `IntervalFromEnd(bool = true)` | `IntervalFromEnd` |
| `SkipWhenOverlapping(bool = true)` | `SkipWhenOverlapping` |
| `LogSkippedOccurrences(bool = true)` | `LogSkippedOccurrences` |

### Differences from Hangfire

| | Hangfire | Local host |
|---|---|---|
| Storage, dashboard, retries | Yes | No |
| Several processes share the work | Yes | No: each process runs its own schedules |
| Minimum interval | Scheduler polling interval (15 s by default) | 1 s |
| Exact interval | Aligned to the clock | Counted from the host start (or the end of the run) |
| Plan cycles | Persisted in storage | In memory, reset on restart |
| Event handlers (`IHandler<TEvent>`) | Yes | Ignored |

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| A handler never runs | Disabled, or a missing prerequisite with `SkipDependents` | Read the startup report line for that handler |
| The handler runs twice per occurrence | Registered in two providers or two service collections | Register it in one place, or filter `Scan` |
| Logs are flooded with "skipped" lines | Short interval with `SkipWhenOverlapping` or `OwnSchedule` | `LogSkippedOccurrences = false` |
| A dependent waits after a restart | Plan cycles start from zero | Expected: it waits for a new cycle of its prerequisites |
| Runs pile up with second intervals | A run takes longer than the interval | `NoOverlap`, `SkipWhenOverlapping` or `IntervalFromEnd` |

## How it works

The local host runs **locally and isolated**. Two apps using it never communicate, and two registrations in the same process (separate service collections) don't coordinate either: each has its own plan cycles, overlap guards, concurrency limit and schedulers. A failing run never counts as a cycle, and never stops other handlers or the host.
