The execution plan declares which recurring handlers wait for which. A dependent never runs on data its prerequisites haven't produced yet. The plan lives in the core package (`ExecutionFlow`) and is validated without any provider; each provider enforces it at run time, so the same plan works in Hangfire, in the [local host](Local-Hosting), and in any future provider.

> **Provider support:** Hangfire, local host. See [Architecture and Providers](Architecture-and-Providers#provider-support). The examples use the Hangfire provider; `options.UsePlan(...)` is the same call in `AddExecutionFlowHosting`.

## Contents

- [Prerequisites](#prerequisites)
- [Make a handler wait for another](#make-a-handler-wait-for-another)
- [Declare dependencies on the handler classes](#declare-dependencies-on-the-handler-classes)
- [Choose how a dependent runs](#choose-how-a-dependent-runs)
- [Configure handlers in classes](#configure-handlers-in-classes)
- [Configure one handler without a plan](#configure-one-handler-without-a-plan)
- [Handle a missing prerequisite](#handle-a-missing-prerequisite)
- [Reference](#reference)
- [Troubleshooting](#troubleshooting)
- [How it works](#how-it-works)

## Prerequisites

The examples are the `Program.cs` of a project created with `dotnet new web` (implicit usings on):

```bash
dotnet add package ExecutionFlow.Hangfire.DependencyInjection
dotnet add package Hangfire.AspNetCore
dotnet add package Hangfire.SqlServer
```

## Make a handler wait for another

```csharp
using ExecutionFlow.Abstractions;
using ExecutionFlow.Attributes;
using ExecutionFlow.Hangfire.DependencyInjection;
using Hangfire;

var builder = WebApplication.CreateBuilder(args);
var connectionString = builder.Configuration.GetConnectionString("hangfire");

var planner = new ExecutionPlanner();
planner.Add<CategorySyncHandler>();
planner.Add<ProductSyncHandler>().DependsOn<CategorySyncHandler>();
var plan = planner.Build();   // validates the plan: cycles and missing prerequisites throw here

builder.Services.AddHangfire(config => config.UseSqlServerStorage(connectionString));
builder.Services.AddHangfireServer();
builder.Services.AddHangfireToExecutionFlow(options => options.UsePlan(plan));

builder.Build().Run();
// CategorySyncHandler runs every 10 minutes; ProductSyncHandler runs each time it completes successfully.

[Recurring("*/10 * * * *")]
public class CategorySyncHandler : IHandler
{
    public Task HandleAsync(FlowContext context, CancellationToken ct) => Task.CompletedTask;
}

public class ProductSyncHandler : IHandler   // a dependent needs no schedule in the default mode
{
    public Task HandleAsync(FlowContext context, CancellationToken ct) => Task.CompletedTask;
}
```

`UsePlan` registers every handler of the plan as a recurring handler, as `Add` does. `Build()` validates the plan before anything runs: dependency cycles are always rejected, and an unavailable prerequisite follows [MissingPrerequisite](#handle-a-missing-prerequisite).

## Declare dependencies on the handler classes

Without a planner, put the dependencies on the handlers. When `UsePlan` isn't called and a registered handler has `[DependsOn]` or `[DependentRun]`, the registered handlers form an **automatic plan** with the same rules:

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
    options.Scan(typeof(CategorySyncHandler).Assembly);
    options.AutomaticPlanMissingPrerequisite = MissingPrerequisite.Throw; // default; or SkipDependents
});

builder.Build().Run();

[Recurring("*/10 * * * *")]
public class CategorySyncHandler : IHandler
{
    public Task HandleAsync(FlowContext context, CancellationToken ct) => Task.CompletedTask;
}

[DependsOn(typeof(CategorySyncHandler))]
[DependentRun(DependentRunMode.MinInterval, "00:20:00")]   // optional
public class ProductSyncHandler : IHandler
{
    public Task HandleAsync(FlowContext context, CancellationToken ct) => Task.CompletedTask;
}
```

`[DependsOn]` can be repeated. With `UsePlan`, the explicit plan is the only one: `[DependsOn]` and `[DependentRun]` on handlers outside it are ignored. In a plan, attribute dependencies are merged with `DependsOn<T>()`.

## Choose how a dependent runs

| Mode | How to set | Behavior |
|---|---|---|
| Default (triggered) | nothing | Runs as soon as every prerequisite completed a new cycle |
| `MinInterval` | `.RunMode(DependentRunMode.MinInterval, TimeSpan.FromMinutes(20))` or `[DependentRun(DependentRunMode.MinInterval, "00:20:00")]` | Triggered the same way, but never less than the interval after its previous run finished. An early trigger is postponed, not lost |
| `OwnSchedule` | `.RunMode(DependentRunMode.OwnSchedule)` or `[DependentRun(DependentRunMode.OwnSchedule)]` | Keeps its own schedule (required). Each occurrence runs only if every prerequisite completed a new cycle; otherwise it is skipped |

```csharp
using ExecutionFlow.Abstractions;
using ExecutionFlow.Attributes;
using ExecutionFlow.Hangfire.DependencyInjection;
using Hangfire;

var builder = WebApplication.CreateBuilder(args);
var connectionString = builder.Configuration.GetConnectionString("hangfire");

var planner = new ExecutionPlanner();
planner.Add<CategorySyncHandler>();
planner.Add<ProductSyncHandler>()
       .DependsOn<CategorySyncHandler>()
       .RunMode(DependentRunMode.MinInterval, TimeSpan.FromMinutes(20));
planner.Add<PriceReportHandler>()
       .Cron("0 * * * *")
       .DependsOn<ProductSyncHandler>()
       .RunMode(DependentRunMode.OwnSchedule);

builder.Services.AddHangfire(config => config.UseSqlServerStorage(connectionString));
builder.Services.AddHangfireServer();
builder.Services.AddHangfireToExecutionFlow(options => options.UsePlan(planner.Build()));

builder.Build().Run();

[Recurring("*/10 * * * *")]
public class CategorySyncHandler : IHandler
{
    public Task HandleAsync(FlowContext context, CancellationToken ct) => Task.CompletedTask;
}

public class ProductSyncHandler : IHandler
{
    public Task HandleAsync(FlowContext context, CancellationToken ct) => Task.CompletedTask;
}

public class PriceReportHandler : IHandler
{
    public Task HandleAsync(FlowContext context, CancellationToken ct) => Task.CompletedTask;
}
```

Rules for every mode:

- A failing run never counts as a cycle.
- A dependent never overlaps itself: if it's running when a prerequisite completes, it's triggered again when it finishes.
- A manual `Trigger` runs the dependent without waiting for its prerequisites, and consumes their current cycles.
- In Hangfire, a skipped run ends in the state `JobState.PrerequisitesNotMet`, with the pending prerequisites as reason. It never reaches a worker and fires no hook.

## Configure handlers in classes

`Add<T>()` returns a `HandlerBuilder<T>`. The same builder is passed to `IHandlerConfiguration<T>` classes, like EF Core's `IEntityTypeConfiguration<T>`:

```csharp
using ExecutionFlow.Abstractions;
using ExecutionFlow.Attributes;
using ExecutionFlow.Hangfire;   // Queue and AutomaticRetry extensions
using ExecutionFlow.Hangfire.DependencyInjection;
using Hangfire;

var builder = WebApplication.CreateBuilder(args);
var connectionString = builder.Configuration.GetConnectionString("hangfire");

var planner = new ExecutionPlanner();
planner.ApplyConfigurationsFromAssembly(typeof(ProductSyncConfiguration).Assembly); // or ApplyConfiguration(new ...)
planner.Add<CategorySyncHandler>().Enabled(true);                                   // inline, same builder

builder.Services.AddHangfire(config => config.UseSqlServerStorage(connectionString));
builder.Services.AddHangfireServer();
builder.Services.AddHangfireToExecutionFlow(options => options.UsePlan(planner.Build()));

builder.Build().Run();

public class ProductSyncConfiguration : IHandlerConfiguration<ProductSyncHandler>
{
    public void Configure(HandlerBuilder<ProductSyncHandler> handler)
    {
        handler.Cron("*/10 * * * *")                      // or .Interval(TimeSpan.FromMinutes(90))
               .Id("product-sync")
               .TimeZone("America/Sao_Paulo")
               .DisplayName("Product Sync")
               .DependsOn<CategorySyncHandler>()         // .RemoveDependency<X>() / .ClearDependencies()
               .RunMode(DependentRunMode.MinInterval, TimeSpan.FromMinutes(20))
               .NoOverlap(TimeSpan.FromMinutes(10))      // or .AllowOverlap()
               .Queue("reports")                         // Hangfire only
               .AutomaticRetry(3);                       // Hangfire only
    }
}

[Recurring("*/10 * * * *")]
public class CategorySyncHandler : IHandler
{
    public Task HandleAsync(FlowContext context, CancellationToken ct) => Task.CompletedTask;
}

public class ProductSyncHandler : IHandler
{
    public Task HandleAsync(FlowContext context, CancellationToken ct) => Task.CompletedTask;
}
```

Only configuration classes? `UsePlanFromAssembly` builds the planner for you:

```csharp
using ExecutionFlow.Abstractions;
using ExecutionFlow.Hangfire.DependencyInjection;
using Hangfire;

var builder = WebApplication.CreateBuilder(args);
var connectionString = builder.Configuration.GetConnectionString("hangfire");

builder.Services.AddHangfire(config => config.UseSqlServerStorage(connectionString));
builder.Services.AddHangfireServer();
builder.Services.AddHangfireToExecutionFlow(options =>
    options.UsePlanFromAssembly(typeof(Program).Assembly,
        t => t.Namespace?.EndsWith(".Hangfire") == true,   // optional filter
        MissingPrerequisite.Throw));                        // optional policy

builder.Build().Run();
```

Like EF's fluent API over data annotations, the builder changes **only what it calls**; every other item keeps its attribute, option or default. Configuring the same handler twice (two classes, or a class and `Add<T>()`) throws.

> ⚠️ **Attention:** a configuration class doesn't say which provider runs it. If an app uses Hangfire and the local host, give each provider's options its own plan and filter the classes (by assembly or namespace). A handler registered in two providers runs in both.

## Configure one handler without a plan

`options.GetPlanOf<T>()` returns the same `HandlerBuilder<T>` for a handler registered with `Scan` or `Add`. It wins over the class's attributes:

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
    options.Scan(typeof(DataSyncHandler).Assembly);
    options.GetPlanOf<DataSyncHandler>().Enabled(false).TimeZone("Europe/Lisbon");
});

builder.Build().Run();

[Recurring("0 8 * * *")]
public class DataSyncHandler : IHandler
{
    public Task HandleAsync(FlowContext context, CancellationToken ct) => Task.CompletedTask;
}
```

When a handler **is** in your plan (`UsePlan`, `UsePlanFromAssembly`), the plan replaces its `GetPlanOf` values as a whole, and `Configure` writes one trace warning. `GetPlanOf<T>()` only configures: it doesn't register the handler.

## Handle a missing prerequisite

A prerequisite is unavailable when it wasn't added to the plan, or when it's disabled (`Enabled(false)`).

| `MissingPrerequisite` | Behavior |
|---|---|
| `Throw` (default) | `Build()` throws `InvalidOperationException` naming both handlers and how to fix it |
| `SkipDependents` | The dependent is disabled, with a reason naming the prerequisite |

```csharp
using ExecutionFlow.Abstractions;
using ExecutionFlow.Attributes;

var planner = new ExecutionPlanner();
planner.Add<CategorySyncHandler>().Enabled(false);
planner.Add<ProductSyncHandler>().DependsOn<CategorySyncHandler>();

var plan = planner.Build(MissingPrerequisite.SkipDependents);
foreach (var step in plan.Steps)
    Console.WriteLine($"{step.HandlerType.Name}: enabled={step.Enabled} {step.SkipReason}");
// CategorySyncHandler: enabled=False disabled
// ProductSyncHandler: enabled=False prerequisite 'CategorySyncHandler' is not enabled (disabled)

[Recurring("*/10 * * * *")]
public class CategorySyncHandler : IHandler
{
    public Task HandleAsync(FlowContext context, CancellationToken ct) => Task.CompletedTask;
}

public class ProductSyncHandler : IHandler
{
    public Task HandleAsync(FlowContext context, CancellationToken ct) => Task.CompletedTask;
}
```

## Reference

### Precedence per item

| Item | Default | Global option | Attribute | `GetPlanOf<T>()` | Plan builder (wins) |
|---|---|---|---|---|---|
| Schedule | — | — | `[Recurring]` / `[RecurringInterval]` | `Cron` / `Interval` | `Cron` / `Interval` |
| Id | `IJobIdGenerator` | — | `Id = ...` | `Id` | `Id` |
| Time zone | UTC | `RecurringTimeZone` | `TimeZone = ...` | `TimeZone` | `TimeZone` |
| Display name | class name | — | `[DisplayName]` | `DisplayName` | `DisplayName` |
| Enabled | on | `GlobalRecurringAutoRun` | — | `Enabled` | `Enabled` |
| Dependencies | none | — | `[DependsOn]` (merged) | `DependsOn` | `DependsOn` / `RemoveDependency` / `ClearDependencies` |
| Run mode | triggered | — | `[DependentRun]` | `RunMode` | `RunMode` |
| Overlap | allowed | — | `[NoOverlap]` | `NoOverlap` / `AllowOverlap` | `NoOverlap` / `AllowOverlap` |
| Queue, retries | Hangfire's, `DisableRecurringRetries` | — | `[Queue]`, `[AutomaticRetry]` | `Queue`, `AutomaticRetry` | `Queue`, `AutomaticRetry` |

### `HandlerBuilder<T>`

| Method | Description |
|---|---|
| `Cron(string)` / `Interval(TimeSpan)` | Schedule |
| `Id(string)` | Recurring job ID ([ID format](Dispatching-Events#id-format)) |
| `TimeZone(string)` | Time zone of the cron |
| `DisplayName(string)` | Dashboard name |
| `Enabled(bool = true)` | Run on schedule |
| `DependsOn<T>()` / `RemoveDependency<T>()` / `ClearDependencies()` | Prerequisites |
| `RunMode(DependentRunMode, TimeSpan?)` | Run mode of a dependent |
| `NoOverlap(TimeSpan)` / `AllowOverlap()` | Overlap control |
| `Queue(string)`, `AutomaticRetry(int, params int[])` | Hangfire extensions (`ExecutionFlow.Hangfire`) |
| `IntervalFromEnd()`, `SkipWhenOverlapping()`, `LogSkippedOccurrences(bool)` | Local host extensions (`ExecutionFlow.Hosting`) |

### `ExecutionFlowOptions`

| Member | Description |
|---|---|
| `UsePlan(ExecutionPlan)` | Registers an explicit plan |
| `UsePlanFromAssembly(assembly, predicate?, policy?)` | Builds a plan from configuration classes |
| `GetPlanOf<T>()` | Configures a registered handler outside the plan |
| `AutomaticPlanMissingPrerequisite` | Policy of the automatic plan (default `Throw`) |

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `Build()` throws naming two handlers | A prerequisite wasn't added or is disabled | Add it, enable it, or use `MissingPrerequisite.SkipDependents` |
| `Build()` throws about a cycle | A depends on B and B on A (directly or not) | Remove one dependency |
| `Configure` throws for an `OwnSchedule` dependent | It has no schedule | Add `[Recurring]` or `.Cron(...)` |
| Configuring the same handler twice throws | Two configuration classes, or a class and `Add<T>()` | Keep one |
| A dependent shows `PrerequisitesNotMet` in Hangfire | Its occurrence ran before every prerequisite completed a new cycle | Expected in `OwnSchedule`; check prerequisite failures |
| `[DependsOn]` is ignored | `UsePlan` was called and the handler isn't in that plan | Add the handler to the plan |
| A `GetPlanOf` setting is ignored, with a trace warning | The handler is in your plan, which replaces `GetPlanOf` | Move the setting to the plan |

## How it works

Each successful run of a handler completes a new **cycle** (generation). Before a dependent is enqueued, every prerequisite must have a cycle newer than the one the dependent last consumed; the dependent then records those cycles as consumed. Hangfire keeps the cycles in the job storage, under a distributed lock, so several servers sharing the storage agree. The local host keeps them in memory, so they start from zero on every start.

In the default mode a dependent is registered in Hangfire with `Cron.Never()` and is enqueued by its prerequisites. A trigger postponed by `MinInterval` is a scheduled job named after the dependent with "(postponed trigger)".
