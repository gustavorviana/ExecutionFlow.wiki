Recurring handlers (`IHandler`) run on a schedule: a cron expression or an interval. Schedules, IDs, time zones, overlap control and on/off are declared with core attributes and options, so every provider reads the same declaration. How precisely a schedule runs depends on the provider: the sections marked **(Hangfire)** apply only to it, and [Local Hosting](Local-Hosting) covers the local host.

> **Provider support:** Hangfire, local host. See [Architecture and Providers](Architecture-and-Providers#provider-support). The examples use the Hangfire provider.

## Contents

- [Prerequisites](#prerequisites)
- [Run a handler on a cron schedule](#run-a-handler-on-a-cron-schedule)
- [Run a handler every N minutes or hours](#run-a-handler-every-n-minutes-or-hours)
- [Run a handler every few seconds (Hangfire)](#run-a-handler-every-few-seconds-hangfire)
- [Keep a stable ID and evaluate the cron in a time zone](#keep-a-stable-id-and-evaluate-the-cron-in-a-time-zone)
- [Prevent overlapping runs](#prevent-overlapping-runs)
- [Turn a handler off or run it only on demand](#turn-a-handler-off-or-run-it-only-on-demand)
- [Choose which server runs a recurring job (Hangfire)](#choose-which-server-runs-a-recurring-job-hangfire)
- [Reference](#reference)
- [Troubleshooting](#troubleshooting)

Every recurring handler needs exactly one schedule: `[Recurring]`, `[RecurringInterval]`, or `Cron`/`Interval` in the [execution plan](Execution-Plan). A handler without a schedule, or with both attributes, fails at `Configure`.

## Prerequisites

Handler classes are `.cs` files in a project that references `ExecutionFlow`. The `Program.cs` examples are a project created with `dotnet new web` (implicit usings on):

```bash
dotnet add package ExecutionFlow.Hangfire.DependencyInjection
dotnet add package Hangfire.AspNetCore
dotnet add package Hangfire.SqlServer
```

## Run a handler on a cron schedule

```csharp
using System.ComponentModel;
using ExecutionFlow.Abstractions;
using ExecutionFlow.Attributes;

[Recurring("0 8 * * *")]          // every day at 08:00 (UTC by default)
[DisplayName("Daily Report")]
public class DailyReportHandler : IHandler
{
    public Task HandleAsync(FlowContext context, CancellationToken ct)
    {
        context.Log.Info("Generating the daily report");
        return Task.CompletedTask;
    }
}
```

The cron has 5 fields (`min hour day month weekday`), or 6 with a leading seconds field.

## Run a handler every N minutes or hours

`[RecurringInterval]` is an alternative when "every N of time" reads better than a cron:

```csharp
using ExecutionFlow.Abstractions;
using ExecutionFlow.Attributes;

[RecurringInterval("00:15:00")]                    // every 15 minutes
public class PriceSyncHandler : IHandler
{
    public Task HandleAsync(FlowContext context, CancellationToken ct) => Task.CompletedTask;
}

[RecurringInterval("01:30:00", Id = "stock-sync")] // every 90 minutes, with a stable ID
public class StockSyncHandler : IHandler
{
    public Task HandleAsync(FlowContext context, CancellationToken ct) => Task.CompletedTask;
}
```

- The format is `[d.]hh:mm:ss` (`"00:00:30"`, `"10:00:00"`, `"1.00:00:00"`). The minimum is one second.
- An interval has no time zone: `RecurringTimeZone` doesn't apply, and a per-handler time zone is ignored with a trace warning.
- **(Hangfire)** Prefer a cron. An interval with an exact cron equivalent (it divides an hour, or a day in whole hours) is registered as that cron in UTC, aligned to the clock: every 15 minutes runs at :00, :15, :30, :45.
- **(Hangfire)** Any other interval (7 min, 90 min, 5 h) runs on a per-minute recurring job that skips each minute until the interval has passed since the last run, with about one minute of precision. Skipped minutes create no job. A manual `Trigger` always runs and counts as the last run.

## Run a handler every few seconds (Hangfire)

Hangfire checks recurring jobs once per **scheduler polling interval** (`BackgroundJobServerOptions.SchedulePollingInterval`, 15 seconds by default), so it can't run a recurring job more often than that. ExecutionFlow can't read the server's options: set `HangfireOptions.SchedulePollingInterval` to the same value.

```csharp
using ExecutionFlow.Abstractions;
using ExecutionFlow.Attributes;
using ExecutionFlow.Hangfire.DependencyInjection;
using Hangfire;

var builder = WebApplication.CreateBuilder(args);
var connectionString = builder.Configuration.GetConnectionString("hangfire");

builder.Services.AddHangfire(config => config.UseSqlServerStorage(connectionString));
builder.Services.AddHangfireServer(o => o.SchedulePollingInterval = TimeSpan.FromSeconds(5));
builder.Services.AddHangfireToExecutionFlow(options =>
{
    options.Scan(typeof(PulseHandler).Assembly);
    options.SchedulePollingInterval = TimeSpan.FromSeconds(5);   // keep it equal to the server's value
});

builder.Build().Run();

[Recurring("*/30 * * * * *")]     // every 30 seconds (6-field cron)
public class PulseHandler : IHandler
{
    public Task HandleAsync(FlowContext context, CancellationToken ct) => Task.CompletedTask;
}

[RecurringInterval("00:00:10")]   // every 10 seconds, as an interval
public class FastPulseHandler : IHandler
{
    public Task HandleAsync(FlowContext context, CancellationToken ct) => Task.CompletedTask;
}
```

- An interval below the polling interval is **raised** to it, with a trace warning: `"00:00:05"` runs as `*/15 * * * * *` with the default polling.
- An interval in seconds that divides a minute (15, 20, 30 s) becomes a 6-field cron. Any other (45 s, `"00:01:30"`) runs on a per-second job that skips until the interval has passed.
- A cron that can run more often than the polling interval is registered unchanged, with a trace warning.

> 💡 **Tip:** the local host (`ExecutionFlow.Hosting`) runs intervals from one second and 6-field crons to the second, without these limits. See [Local Hosting](Local-Hosting).

## Keep a stable ID and evaluate the cron in a time zone

Without an `Id`, the recurring job ID is the handler's full type name (or the result of your `IJobIdGenerator`), so renaming the class creates a new job. An explicit `Id` always wins over the generator; it must follow the [ID format](Dispatching-Events#id-format), and an invalid `Id` fails when the handler is registered.

The cron is evaluated in the handler's time zone. Precedence: execution plan / `GetPlanOf<T>().TimeZone(...)` > attribute `TimeZone` > `RecurringTimeZone` > UTC. On .NET Framework only Windows time zone IDs exist. Unknown IDs fail at `Configure`.

```csharp
using ExecutionFlow.Abstractions;
using ExecutionFlow.Attributes;
using ExecutionFlow.Hangfire.DependencyInjection;
using Hangfire;

var builder = WebApplication.CreateBuilder(args);
var connectionString = builder.Configuration.GetConnectionString("hangfire");

builder.Services.AddHangfire(config => config.UseSqlServerStorage(connectionString));
builder.Services.AddHangfireServer();
builder.Services.AddHangfireToExecutionFlow(options =>
{
    options.Scan(typeof(DailyReportHandler).Assembly);
    options.RecurringTimeZone = "America/Sao_Paulo";                   // default for every cron
    options.GetPlanOf<WeeklyReportHandler>().TimeZone("Europe/Lisbon"); // per handler, wins over the attribute
});

builder.Build().Run();

[Recurring("0 8 * * *", Id = "daily-report")]                          // America/Sao_Paulo (the option)
public class DailyReportHandler : IHandler
{
    public Task HandleAsync(FlowContext context, CancellationToken ct) => Task.CompletedTask;
}

[Recurring("0 9 * * 1", Id = "weekly-report", TimeZone = "America/New_York")]  // Europe/Lisbon (GetPlanOf wins)
public class WeeklyReportHandler : IHandler
{
    public Task HandleAsync(FlowContext context, CancellationToken ct) => Task.CompletedTask;
}
```

> ⚠️ **Attention:** changing an `Id` creates a new recurring job. Turn on `RemoveOrphanRecurringJobs` to remove the old one.

## Prevent overlapping runs

If a run takes longer than the schedule, providers start the next one in parallel by default. `[NoOverlap(timeoutSeconds)]` prevents it: a run that starts while another is in progress waits for it, and fails if the timeout passes first. The timeout is mandatory.

```csharp
using ExecutionFlow.Abstractions;
using ExecutionFlow.Attributes;

[Recurring("*/5 * * * *"), NoOverlap(600)]   // waits up to 10 minutes for the previous run
public class ImportHandler : IHandler
{
    public async Task HandleAsync(FlowContext context, CancellationToken ct)
    {
        await Task.Delay(TimeSpan.FromMinutes(7), ct);
    }
}
```

`[NoOverlap]` is in the core package, so every provider honors it, and the handler doesn't depend on Hangfire's `[DisableConcurrentExecution]` (which still works in Hangfire). In the execution plan, `NoOverlap(TimeSpan)`/`AllowOverlap()` win over the attribute, and dependents never overlap.

## Turn a handler off or run it only on demand

`GlobalRecurringAutoRun` and `GetPlanOf<T>().Enabled(...)` turn handlers on or off in every provider. In Hangfire, a handler that doesn't auto-run is registered with `Cron.Never()`; this applies to the **whole storage**, and the last `Build()` wins. Hangfire's `IRecurringTrigger` runs a handler on demand, whether or not it auto-runs.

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
    options.Scan(typeof(DataSyncHandler).Assembly);
    options.GlobalRecurringAutoRun = true;                  // default: run on schedule
    options.GetPlanOf<DataSyncHandler>().Enabled(false);    // never on schedule, only via Trigger
    options.DisableRecurringRetries = true;                 // default: no automatic retries for recurring jobs
    options.RemoveOrphanRecurringJobs = true;               // remove ExecutionFlow recurring jobs no longer in code
});

var app = builder.Build();

app.MapPost("/admin/sync", (IRecurringTrigger trigger) =>
{
    trigger.Trigger(typeof(DataSyncHandler));   // uses the handler's ID (explicit Id or generated)
    trigger.Trigger("data-sync");               // or by recurring job ID
    return Results.Accepted();
});

app.Run();

[Recurring("0 * * * *", Id = "data-sync")]
public class DataSyncHandler : IHandler
{
    public Task HandleAsync(FlowContext context, CancellationToken ct) => Task.CompletedTask;
}
```

`RemoveOrphanRecurringJobs` only removes ExecutionFlow recurring jobs. Recurring jobs created directly with Hangfire, or by other apps on the same storage, are left alone.

## Choose which server runs a recurring job (Hangfire)

Use Hangfire queues: put `[Queue("reports")]` on the handler (or `.Queue("reports")` in the [execution plan](Execution-Plan)) and let only that server listen to the `reports` queue.

```csharp
using ExecutionFlow.Abstractions;
using ExecutionFlow.Attributes;
using ExecutionFlow.Hangfire.DependencyInjection;
using Hangfire;

var builder = WebApplication.CreateBuilder(args);
var connectionString = builder.Configuration.GetConnectionString("hangfire");

builder.Services.AddHangfire(config => config.UseSqlServerStorage(connectionString));
builder.Services.AddHangfireServer(o => o.Queues = new[] { "reports" });   // this server only runs "reports"
builder.Services.AddHangfireToExecutionFlow(options => options.Scan(typeof(HourlyReportHandler).Assembly));

builder.Build().Run();

[Recurring("0 * * * *"), Queue("reports")]
public class HourlyReportHandler : IHandler
{
    public Task HandleAsync(FlowContext context, CancellationToken ct) => Task.CompletedTask;
}
```

## Reference

### Attributes

| Attribute | Parameters | Description |
|---|---|---|
| `[Recurring(cron)]` | `Id`, `TimeZone` | Cron schedule (5 or 6 fields) |
| `[RecurringInterval(interval)]` | `Id` | Interval `[d.]hh:mm:ss`, minimum 1 s |
| `[NoOverlap(timeoutSeconds)]` | — | A run waits for the previous one, up to the timeout |
| `[DependsOn(typeof(T))]` | — | Prerequisite in the [execution plan](Execution-Plan) |
| `[DependentRun(mode, interval)]` | — | Run mode of a dependent in the [execution plan](Execution-Plan) |

### Options

`GlobalRecurringAutoRun` and `RecurringTimeZone` exist in every provider's options; the others are Hangfire's (`HangfireOptions`). For the local host, see [Local Hosting → HostingOptions](Local-Hosting#hostingoptions).

| Option | Type | Default | Description |
|---|---|---|---|
| `GlobalRecurringAutoRun` | `bool` | `true` | Run recurring jobs on schedule (off = `Cron.Never()`) |
| `RecurringTimeZone` | `string` | `null` (UTC) | Default time zone for crons |
| `DisableRecurringRetries` | `bool` | `true` | No automatic retries for recurring jobs |
| `RemoveOrphanRecurringJobs` | `bool` | `false` | Remove ExecutionFlow recurring jobs no longer in code |
| `SchedulePollingInterval` | `TimeSpan` | 15 s | Must equal the server's polling interval |

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `Configure` fails: recurring handler without a schedule | `IHandler` with no `[Recurring]`/`[RecurringInterval]`, or with both | Add exactly one schedule |
| A 5-second interval runs every 15 seconds | Raised to the scheduler polling interval | Lower `SchedulePollingInterval` on the server **and** in the options |
| A new recurring job appeared after renaming the class | The default ID is the type's full name | Set `Id = "..."`; enable `RemoveOrphanRecurringJobs` |
| A handler stopped running on schedule after another app started | Auto-run is storage-wide; the last `Build()` won | Use the same auto-run settings in every app sharing the storage |
| A run fails with a timeout | `[NoOverlap]` waited for the previous run longer than the timeout | Raise the timeout or shorten the run |
