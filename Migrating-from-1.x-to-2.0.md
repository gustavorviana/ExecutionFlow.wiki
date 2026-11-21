This guide takes an application from ExecutionFlow **1.0.2** to **2.x**. Most applications only need steps 1 to 4. The rest applies only if you use the API mentioned in the step.

> 💡 **Tip:** upgrade every package at the same time. The version is the same for all ExecutionFlow packages, and mixing 1.x and 2.x packages is not supported.

## Contents

- [Before you start](#before-you-start)
- [Step 1: Update the packages](#step-1-update-the-packages)
- [Step 2: Fix custom IDs and recurring IDs](#step-2-fix-custom-ids-and-recurring-ids)
- [Step 3: Fix moved namespaces](#step-3-fix-moved-namespaces)
- [Step 4: Replace SetCustomId](#step-4-replace-setcustomid)
- [Step 5: Make sure every recurring handler has a schedule](#step-5-make-sure-every-recurring-handler-has-a-schedule)
- [Step 6: Set every option inside Configure](#step-6-set-every-option-inside-configure)
- [Step 7: Review lifecycle hooks](#step-7-review-lifecycle-hooks)
- [Step 8: Review execution manager calls](#step-8-review-execution-manager-calls)
- [Step 9: Review log messages](#step-9-review-log-messages)
- [Step 10: Review the DI registration](#step-10-review-the-di-registration)
- [Step 11: Replace obsolete members](#step-11-replace-obsolete-members)
- [Behavior changes with no code change](#behavior-changes-with-no-code-change)
- [What's new in 2.0](#whats-new-in-20)

## Before you start

- Finish or drain the jobs created by 1.x if you rely on **deduplication**: jobs created by 1.x have no deduplication reservation key, so 2.x doesn't see them as duplicates (see [Behavior changes](#behavior-changes-with-no-code-change)).
- Turn on `TreatWarningsAsErrors` temporarily, or look at the build warnings after upgrading: obsolete members (step 11) are only warnings.

## Step 1: Update the packages

The examples in this guide are the `Program.cs` of a project created with `dotnet new web` (implicit usings on), or a `.cs` file added to it, with these packages plus `Hangfire.AspNetCore` and `Hangfire.SqlServer`:

```xml
<PackageReference Include="ExecutionFlow" Version="2.0.0" />
<PackageReference Include="ExecutionFlow.Hangfire" Version="2.0.0" />
<PackageReference Include="ExecutionFlow.Hangfire.DependencyInjection" Version="2.0.0" />
<PackageReference Include="ExecutionFlow.Hangfire.Console" Version="2.0.0" />
```

`ExecutionFlow.Hangfire.DependencyInjection` now requires `Microsoft.Extensions.*` **6.0** or later (1.x required 10.0), so it can be used by older apps too.

## Step 2: Fix custom IDs and recurring IDs

Every ID now follows a single format: `ICustomIdEvent.CustomId`, `[Recurring(Id = ...)]`, IDs returned by a custom `IJobIdGenerator`, and the IDs given to `IsRunning`, `IsPending`, `Cancel`, `Retry` and `Trigger`. An ID can contain:

- letters and digits of any language, accents included;
- the characters ``_ - . + ` [ ] , =`` and the space;
- no space at the start or end.

Anything else throws `ArgumentException` before anything is stored or read. The most common case is `:` as a separator:

```csharp
using ExecutionFlow.Abstractions;

public class TenantOrderEvent : ICustomIdEvent
{
    public string TenantId { get; set; }
    public string OrderId { get; set; }

    // 1.x: public string CustomId => $"tenant:{TenantId}:order:{OrderId}";   (2.x throws ArgumentException on Publish)
    public string CustomId => $"tenant-{TenantId}-order-{OrderId}";
}
```

Check the same thing in a custom `IJobIdGenerator`:

```csharp
using ExecutionFlow.Hangfire;

public class MyJobIdGenerator : IJobIdGenerator
{
    // 1.x: return $"myapp:{handlerType.Name.ToLowerInvariant()}";   (2.x throws when the handler is registered)
    public string GenerateId(Type handlerType) => $"myapp.{handlerType.Name.ToLowerInvariant()}";
}
```

> ⚠️ **Attention:** changing a recurring job's ID creates a new recurring job in Hangfire. Turn on `RemoveOrphanRecurringJobs` to remove the old one, or delete it from the dashboard.

See [Dispatching Events → ID format](Dispatching-Events#id-format) for the full rule.

## Step 3: Fix moved namespaces

Two types moved from `ExecutionFlow.Hangfire` to the core namespace `ExecutionFlow.Abstractions`, so they no longer depend on Hangfire:

| Type | 1.x namespace | 2.x namespace |
|---|---|---|
| `DeduplicationBehavior` | `ExecutionFlow.Hangfire` | `ExecutionFlow.Abstractions` |
| `ICustomNameEvent` | `ExecutionFlow.Hangfire` | `ExecutionFlow.Abstractions` |

Add the `using` where these types are named:

```csharp
using ExecutionFlow.Abstractions;   // new: DeduplicationBehavior and ICustomNameEvent live here
using ExecutionFlow.Hangfire.DependencyInjection;
using Hangfire;

var builder = WebApplication.CreateBuilder(args);
var connectionString = builder.Configuration.GetConnectionString("hangfire");

builder.Services.AddHangfire(config => config.UseSqlServerStorage(connectionString));
builder.Services.AddHangfireServer();
builder.Services.AddHangfireToExecutionFlow(options =>
{
    options.Scan(typeof(NotificationHandler).Assembly);
    options.DeduplicationBehavior = DeduplicationBehavior.SkipIfExists;
});

builder.Build().Run();

public class NotificationEvent : ICustomNameEvent
{
    public string UserId { get; set; }
    public string CustomName => $"Notify user {UserId}";
}

public class NotificationHandler : IHandler<NotificationEvent>
{
    public Task HandleAsync(FlowContext<NotificationEvent> context, CancellationToken ct) => Task.CompletedTask;
}
```

The `DeduplicationBehavior` property moved from `HangfireOptions` to its base class `ExecutionFlowOptions`, so `options.DeduplicationBehavior = ...` still compiles.

## Step 4: Replace SetCustomId

`FlowContext.SetCustomId` is obsolete and will be removed in 3.0. Deduplication only uses the custom ID known at publish time, so an ID set inside the handler never deduplicated anything. Move the ID to the event:

```csharp
using ExecutionFlow.Abstractions;

// 1.x: the handler called context.SetCustomId($"import-{context.Event.BatchId}");
// 2.x: the event carries the ID, so it exists at publish time
public class ImportEvent : ICustomIdEvent
{
    public string BatchId { get; set; }
    public string CustomId => $"import-{BatchId}";
}

public class ImportHandler : IHandler<ImportEvent>
{
    public Task HandleAsync(FlowContext<ImportEvent> context, CancellationToken ct)
    {
        context.Log.Info("Importing batch {BatchId} (job {CustomId})", context.Event.BatchId, context.CustomId);
        return Task.CompletedTask;
    }
}
```

## Step 5: Make sure every recurring handler has a schedule

Every `IHandler` (recurring handler) needs exactly one schedule: `[Recurring("<cron>")]` or the new `[RecurringInterval("hh:mm:ss")]`, or a `Cron`/`Interval` in the [execution plan](Execution-Plan). A recurring handler without a schedule, or with both attributes, now fails at `Configure` with a message naming the handler. In 1.x it failed later, at `Build()`, with a less clear error.

## Step 6: Set every option inside Configure

Options are a fixed snapshot. Every option, methods **and** properties, must be set inside the `Configure` callback; setting one afterwards throws `InvalidOperationException`.

```csharp
using ExecutionFlow.Hangfire;
using Hangfire;

GlobalConfiguration.Configuration.UseSqlServerStorage("Server=localhost;Database=Hangfire;Integrated Security=true;TrustServerCertificate=true");

var setup = new HangfireSetup();

// 1.x: worked; 2.x: throws InvalidOperationException
// HangfireOptions saved = null;
// setup.Configure(options => saved = options);
// saved.RemoveOrphanRecurringJobs = true;

// 2.x: set everything inside the callback
setup.Configure(options =>
{
    options.Scan(typeof(Program).Assembly);
    options.RemoveOrphanRecurringJobs = true;
});
setup.ConfigureActivator().Build();
```

## Step 7: Review lifecycle hooks

| Change | What to do |
|---|---|
| `ExecutionEvent.Duration` was removed. `Duration` now lives on `ExecutionSucceededEvent`, `ExecutionFailedEvent` and `ExecutionRetryingEvent`. | Read `Duration` only in `OnSucceeded`, `OnFailed` and `OnRetrying`. |
| `OnFailed` fires only when the job fails **for good** (no retries left). Each intermediate failure fires `OnRetrying`, which now carries the `Exception`. | If you alerted on every failed attempt in `OnFailed`, move that to `OnRetrying`. |
| A retry fires `OnRetrying` once, when it's scheduled, not again when it becomes due. | Remove any de-duplication you wrote for double `OnRetrying` calls. |
| Hook exceptions no longer reach Hangfire: each hook runs isolated and the job's state change goes on. | To see hook errors, set `options.HookErrorHandler`. |
| The `ExecutionEvent` constructor lost its `duration` parameter; the `ExecutionRetryingEvent` constructor gained `exception` before `duration`. | Only affects code (usually tests) that creates these events. |

`Duration` is now correct on hosts outside UTC; in 1.x it was off by the UTC offset. See [Lifecycle Hooks](Lifecycle-Hooks).

## Step 8: Review execution manager calls

| Change | What to do |
|---|---|
| `Cancel(string)` and `Cancel(Type)` return `bool`. | Only breaks your own implementations of `IExecutionManager` (fakes in tests). |
| `IsRunning`, `IsPending`, `Cancel` and `Retry` throw for a `null` (`ArgumentNullException`), empty or whitespace-only ID (`ArgumentException`), instead of returning `false`. An ID outside the [ID format](Dispatching-Events#id-format) also throws. | Validate IDs that come from requests before calling the manager, or catch `ArgumentException` and return `400`. |
| `IRecurringTrigger.Trigger("")` throws `ArgumentException` instead of `ArgumentNullException`. | Adjust `catch` blocks if any. |
| `JobState` gained `Scheduled` and `PrerequisitesNotMet`. | Add the cases to `switch` statements over `JobState`. |
| `GetJobs` is lazy and returns only ExecutionFlow jobs. | Call `.ToList()` before enumerating twice or doing slow work per item. |
| For recurring jobs, `JobInfo.EventTypeName` is `null` (it was `"DispatchRecurringAsync"`), and the new `JobInfo.HandlerType` holds the handler. | Use `job.EventTypeName ?? job.HandlerType?.Name` to display a job. |
| `Cancel` also cancels **scheduled** jobs. | — |

See [Execution Manager](Execution-Manager).

## Step 9: Review log messages

`context.Log` messages are now `ILogger`-style templates: each `{placeholder}`, named or numeric, takes the argument in the same position, and `{{`/`}}` are literal braces. Messages written for `string.Format` with `{0}`, `{1}` in order keep working.

Two things change:

- A value interpolated into the message (`$"Order {order.Id}"`) is now part of the template. A `{` or `}` in that value breaks the template, and a line break forges log lines. Pass outside values as arguments:

```csharp
using ExecutionFlow.Abstractions;

public class OrderEvent
{
    public string Id { get; set; }
}

public class OrderHandler : IHandler<OrderEvent>
{
    public Task HandleAsync(FlowContext<OrderEvent> context, CancellationToken ct)
    {
        // 1.x: context.Log.Info($"Processing order {context.Event.Id}");
        context.Log.Info("Processing order {OrderId}", context.Event.Id);
        return Task.CompletedTask;
    }
}
```

- A custom `ConsoleConfig.Formatter` receives the template and the arguments. If it called `string.Format`, it now fails on named placeholders. Remove the custom formatter or keep the default formatting.

## Step 10: Review the DI registration

- Register **either** `AddHangfireToExecutionFlow` (full mode, which also publishes) **or** `AddExecutionFlowDispatcher` (producer-only) in one container. In 1.x both could coexist; registering both now throws, saying which one to keep.
- Apps **without** a generic host (no `Host.CreateApplicationBuilder` or ASP.NET Core) must call `StartExecutionFlow()` after building the provider, so filters and recurring jobs are registered at startup:

```csharp
using ExecutionFlow.Hangfire.DependencyInjection;
using Hangfire;

var services = new ServiceCollection();
services.AddHangfire(config => config.UseSqlServerStorage("Server=localhost;Database=Hangfire;Integrated Security=true;TrustServerCertificate=true"));
services.AddHangfireToExecutionFlow(options => options.Scan(typeof(Program).Assembly));

using var provider = services.BuildServiceProvider();
provider.StartExecutionFlow();   // new in 2.0: builds ExecutionFlow without a generic host
```

- Producer-only registrations now also provide `IExecutionManager`, so a producer can check, cancel or retry jobs.
- Only one **full** Hangfire setup is active per process: a second full `Build()` replaces the first one's filters instead of adding more. `Build()` no longer reuses `JobActivator.Current` from another setup; without DI, call `setup.ConfigureActivator()`.

## Step 11: Replace obsolete members

These members still work in 2.x and will be removed in 3.0:

| Obsolete | Replacement |
|---|---|
| `FlowContext.SetCustomId(id)` | `ICustomIdEvent.CustomId` on the event (step 4) |
| `options.SetJobAutoRun<T>(false)` | `options.GetPlanOf<T>().Enabled(false)` |
| `options.SetJobTimeZone<T>(tz)` | `options.GetPlanOf<T>().TimeZone(tz)` |
| `HangfireAutoRunFilter` | Nothing: it is no longer registered. Auto-run is decided when the recurring job is registered. |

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
    options.Scan(typeof(ManualOnlyHandler).Assembly);

    // 1.x: options.SetJobAutoRun<ManualOnlyHandler>(false);
    // 1.x: options.SetJobTimeZone<ManualOnlyHandler>("Europe/Lisbon");
    options.GetPlanOf<ManualOnlyHandler>().Enabled(false).TimeZone("Europe/Lisbon");
});

builder.Build().Run();

[Recurring("0 8 * * *")]
public class ManualOnlyHandler : IHandler
{
    public Task HandleAsync(FlowContext context, CancellationToken ct) => Task.CompletedTask;
}
```

## Behavior changes with no code change

- **Deduplication** checks a reservation key per custom ID, under a short distributed lock. Jobs created by 1.x have no key, so they are not seen as duplicates. A job is now active while enqueued, scheduled (including a failed job waiting for a retry), awaiting or processing.
- **Auto-run applies to the whole storage.** A handler that doesn't auto-run is registered with `Cron.Never()`, and the last `Build()` wins. In 1.x the server that fired the tick decided.
- **`RemoveOrphanRecurringJobs`** only removes ExecutionFlow recurring jobs. Jobs created directly with Hangfire, or by other apps on the same storage, are left alone.
- **Unregistered event types.** A job whose event type has no handler on the consumer fails without retries. Set `RetryUnregisteredEventJobs = true` if consumers with different handlers share a queue.
- **Dashboard names.** Names that nothing defines now come from `IJobIdGenerator` (the full type name by default) instead of the class name. Hangfire's `[JobDisplayName]` on `HandleAsync` is honored, after `ICustomNameEvent`. A missing `IHangfireJobName` no longer breaks the dashboard. See [Configuration → Job Name Resolution Order](Configuration#job-name-resolution-order).
- **Flow parameters.** Writing or removing an infrastructure parameter with a different casing (`"performcontext"`) throws; in 1.x it silently overwrote it.
- **Custom name only from the event.** `HangfireJobInfo.Create` returns `null` for non-ExecutionFlow jobs, and `GetExpectedName` moved to `JobDisplayNameResolver`. Only affects code that customizes naming.

## What's new in 2.0

| Feature | Page |
|---|---|
| Interval schedules (`[RecurringInterval]`), schedules below one minute, per-handler time zone, stable recurring `Id` | [Recurring Jobs](Recurring-Jobs) |
| `[NoOverlap]` to prevent overlapping runs | [Recurring Jobs](Recurring-Jobs#prevent-overlapping-runs) |
| Execution plan: dependencies between recurring handlers, run modes, `[DependsOn]`, `[DependentRun]` | [Execution Plan](Execution-Plan) |
| Handler configuration classes (`IHandlerConfiguration<T>`, EF Core style) and `GetPlanOf<T>()` | [Execution Plan](Execution-Plan#configure-handlers-in-classes) |
| `ExecutionFlow.Hosting`: recurring handlers in the .NET Generic Host, without Hangfire | [Local Hosting](Local-Hosting) |
| `ExecutionFlow.Extensions.Logging`: `context.Log` to `ILogger` | [Console Logging & Progress Bars](Console-Logging-&-Progress-Bars#send-logs-to-ilogger) |
| `[Deduplication]` per event type, lock timeout options | [Dispatching Events](Dispatching-Events#deduplication) |
| `FlowContext.JobId`, `AttemptNumber`, `GetPerformContext()` | [Flow Context & Parameters](Flow-Context-&-Parameters) |
| `HookErrorHandler` | [Lifecycle Hooks](Lifecycle-Hooks#handle-hook-errors) |
| `IExecutionManager` on producer-only hosts, `HangfireSetup.ExecutionManager` | [Execution Manager](Execution-Manager) |
| `ConsoleConfig.MinimumLevel`, `IExecutionLoggerContextFactory` | [Console Logging & Progress Bars](Console-Logging-&-Progress-Bars) |
