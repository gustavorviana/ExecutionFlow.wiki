This page configures the **Hangfire provider** (`ExecutionFlow.Hangfire`, `ExecutionFlow.Hangfire.DependencyInjection`). The core options (`ExecutionFlowOptions`) are listed here too, because `HangfireOptions` inherits them; they work the same in every provider.

## Contents

- [Prerequisites](#prerequisites)
- [Full Setup (With DI)](#full-setup-with-di)
- [Full Setup (Without DI)](#full-setup-without-di)
- [Startup and Configuration Rules](#startup-and-configuration-rules)
- [Recommended Project Layout](#recommended-project-layout)
- [Options Reference](#options-reference)
- [Extension Points](#extension-points)
- [DI Registration Methods](#di-registration-methods)
- [Hangfire Dashboard Integration](#hangfire-dashboard-integration)

## Prerequisites

The examples are the `Program.cs` of a project created with `dotnet new web` (implicit usings on):

```bash
dotnet add package ExecutionFlow.Hangfire.DependencyInjection
dotnet add package ExecutionFlow.Hangfire.Console
dotnet add package ExecutionFlow.Extensions.Logging
dotnet add package Hangfire.AspNetCore
dotnet add package Hangfire.SqlServer
```

## Full Setup (With DI)

```csharp
using ExecutionFlow.Abstractions;
using ExecutionFlow.Abstractions.Events;
using ExecutionFlow.Attributes;
using ExecutionFlow.Extensions.Logging;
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
    // Handlers
    options.Scan(typeof(CategorySyncHandler).Assembly);

    // Logging: Hangfire console and ILogger
    options.ConfigureConsole();
    options.AddMicrosoftLogging();

    // Recurring job control
    options.GlobalRecurringAutoRun = true;
    options.DisableRecurringRetries = true;
    options.RemoveOrphanRecurringJobs = true;
    options.RecurringTimeZone = "America/Sao_Paulo";
    options.GetPlanOf<ManualOnlyHandler>().Enabled(false);

    // Execution plan (optional)
    var planner = new ExecutionPlanner();
    planner.Add<CategorySyncHandler>();
    planner.Add<ProductSyncHandler>().DependsOn<CategorySyncHandler>();
    options.UsePlan(planner.Build());

    // Deduplication
    options.DeduplicationBehavior = DeduplicationBehavior.SkipIfExists;

    // Lifecycle hooks
    options.AddStateHandler<JobMonitor>();
    options.HookErrorHandler = error => Console.WriteLine(error.Exception);
});

var app = builder.Build();
app.UseHangfireDashboard("/hangfire", new DashboardOptions().UseExecutionFlowJobNames(app.Services));
app.Run();

[Recurring("*/10 * * * *")]
public class CategorySyncHandler : IHandler
{
    public Task HandleAsync(FlowContext context, CancellationToken ct) => Task.CompletedTask;
}

public class ProductSyncHandler : IHandler
{
    public Task HandleAsync(FlowContext context, CancellationToken ct) => Task.CompletedTask;
}

[Recurring("0 0 * * *")]
public class ManualOnlyHandler : IHandler
{
    public Task HandleAsync(FlowContext context, CancellationToken ct) => Task.CompletedTask;
}

public class JobMonitor : IOnFailed
{
    public void OnFailed(ExecutionFailedEvent e) => Console.WriteLine($"Job {e.JobId} failed: {e.Exception.Message}");
}
```

## Full Setup (Without DI)

```csharp
using ExecutionFlow.Abstractions;
using ExecutionFlow.Abstractions.Events;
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
    options.Scan(typeof(JobMonitor).Assembly);
    options.ConfigureConsole();
    options.RemoveOrphanRecurringJobs = true;
    options.AddStateHandler<JobMonitor>();
});
IEventDispatcher dispatcher = setup.ConfigureActivator().Build();
IExecutionManager manager = setup.ExecutionManager;

using var server = new BackgroundJobServer();
Console.ReadLine();

public class JobMonitor : IOnFailed
{
    public void OnFailed(ExecutionFailedEvent e) => Console.WriteLine($"Job {e.JobId} failed");
}
```

> 💡 **Tip:** prefer DI. Without DI, ExecutionFlow uses a small built-in activator. It's an internal fallback that only activates ExecutionFlow's handlers, hooks and loggers, not a DI container for your app (no scopes, no disposal).

## Startup and Configuration Rules

- Options are a fixed snapshot: every option (methods **and** properties) must be set inside `Configure`; changing one afterwards throws `InvalidOperationException`.
- With DI, ExecutionFlow is built when the dispatcher is first resolved. Apps running a generic host (`Host.CreateApplicationBuilder`, ASP.NET Core) get that at startup automatically. Apps without a host must call `provider.StartExecutionFlow()` after building the provider (see [Hangfire Consumer Setup](Hangfire-Consumer-Setup#apps-without-a-generic-host)).
- Hangfire's filters and job activator are process-wide, so only **one full Hangfire setup** is active per process: a second full `Build()` replaces the previous one's filters (its dispatcher keeps publishing, but its hooks stop). Producer-only setups are unlimited.
- Without DI, call `setup.ConfigureActivator()` so Hangfire activates handlers through the setup; `Build()` and `ConfigureActivator()` share the same activator, in either order. The built-in activator registers types as singletons, creates other concrete types as transient, and throws on a constructor cycle.

## Recommended Project Layout

Put handlers in their own project (like `Examples/ExecutionFlow.Examples.Handlers`), depending only on `ExecutionFlow`, the event contracts, and abstractions — not on infrastructure (databases, Docker, external clients). Implementations live in the consumer and are injected through interfaces.

This lets both the consumer (`AddHangfireToExecutionFlow`) and the producer (`AddExecutionFlowDispatcher`, and any dashboard host) reference the handlers' assembly without pulling in the consumer's infrastructure.

## Options Reference

### ExecutionFlowOptions (all providers)

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `DeduplicationBehavior` | `DeduplicationBehavior` | `Disabled` | Default duplicate handling (override per event with `[Deduplication]`) |
| `AutomaticPlanMissingPrerequisite` | `MissingPrerequisite` | `Throw` | Policy of the automatic [execution plan](Execution-Plan) |
| `OnTypeLoadFailure` | `Action<AssemblyTypeScanContext>` | `null` | Called when `Scan` can't load some types |

| Method | Description |
|---|---|
| `Scan(assembly[, predicate])`, `Add(type)` | Register handlers |
| `UsePlan(plan)`, `UsePlanFromAssembly(...)` | Register an [execution plan](Execution-Plan) |
| `GetPlanOf<T>()` / `GetPlanOf(type)` | Configure a registered recurring handler |
| `AddLogger<T>()` / `AddLogger(type)` | Add a logger factory (see [Write a Custom Logger](Logging#write-a-custom-logger)) |

### HangfireOptions

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `GlobalRecurringAutoRun` | `bool` | `true` | Run recurring jobs on schedule (off = `Cron.Never()`, trigger only) |
| `RecurringTimeZone` | `string` | `null` (UTC) | Default time zone for crons |
| `RemoveOrphanRecurringJobs` | `bool` | `false` | Delete ExecutionFlow recurring jobs no longer in code |
| `DisableRecurringRetries` | `bool` | `true` | No automatic retries for recurring jobs |
| `SchedulePollingInterval` | `TimeSpan` | 15 s | Must equal the server's `SchedulePollingInterval` |
| `DeduplicationLockTimeout` | `TimeSpan` | 1 s | Max wait for the per-custom-ID deduplication lock |
| `CreateOnDeduplicationLockTimeout` | `bool` | `false` | Create the job anyway when the lock times out, instead of throwing |
| `RetryUnregisteredEventJobs` | `bool` | `false` | Retry event jobs whose event type has no handler on the consumer |
| `HookErrorHandler` | `Action<HookErrorContext>` | `null` (trace warning) | Receives lifecycle hook exceptions |

| Method | Description |
|---|---|
| `AddStateHandler<T>()` / `AddStateHandler(type)` | Register a [lifecycle hook](Lifecycle-Hooks) class |
| `SetJobName<T>()` / `SetJobName(type)` | Custom `IHangfireJobName` for the dashboard |
| `SetJobIdGeneratorType<T>()` / `SetJobIdGeneratorType(type)` | Custom `IJobIdGenerator` for recurring IDs |
| `AddOption<T>(value)` | Make a value injectable as `IHangfireOption<T>` |
| `SetJobAutoRun<T>(bool)`, `SetJobTimeZone<T>(string)` | **Obsolete since 2.0:** use `GetPlanOf<T>().Enabled(...)` / `.TimeZone(...)` |

For the local host options, see [Local Hosting](Local-Hosting#hostingoptions).

## Extension Points

```csharp
using System.Reflection;
using ExecutionFlow.Abstractions;
using ExecutionFlow.Attributes;
using ExecutionFlow.Hangfire;
using ExecutionFlow.Hangfire.DependencyInjection;
using Hangfire;
using Hangfire.Common;

var builder = WebApplication.CreateBuilder(args);
var connectionString = builder.Configuration.GetConnectionString("hangfire");

builder.Services.AddHangfire(config => config.UseSqlServerStorage(connectionString));
builder.Services.AddHangfireServer();
builder.Services.AddHangfireToExecutionFlow(options =>
{
    options.Scan(typeof(ReportHandler).Assembly);

    options.SetJobIdGeneratorType<MyJobIdGenerator>();   // recurring IDs (an explicit Id always wins)
    options.SetJobName<MyJobName>();                     // dashboard names
    options.AddOption(new ReportConfig { MaxRows = 500 });

    options.OnTypeLoadFailure = context =>
        Console.WriteLine($"Failed to load types from {context.Assembly.FullName}: {context.Exception.Message} " +
                          $"({context.LoadedTypes.Count} types loaded)");
});

var app = builder.Build();
app.UseHangfireDashboard("/hangfire", new DashboardOptions().UseExecutionFlowJobNames(app.Services));
app.Run();

// IDs must follow the ID format: ':' would throw
public class MyJobIdGenerator : IJobIdGenerator
{
    public string GenerateId(Type handlerType) => $"myapp.{handlerType.Name.ToLowerInvariant()}";
}

// Keeps the default rules and adds a prefix
public class MyJobName : DefaultHangfireJobName
{
    public MyJobName(IJobIdGenerator idGenerator, IExecutionFlowRegistry registry)
        : base(idGenerator, registry)
    {
    }

    public override string GetName(Job job) => $"[MyApp] {base.GetName(job)}";
}

public class ReportConfig
{
    public int MaxRows { get; set; }
}

[Recurring("0 * * * *")]
public class ReportHandler : IHandler
{
    private readonly IHangfireOption<ReportConfig> _config;

    public ReportHandler(IHangfireOption<ReportConfig> config)
    {
        _config = config;
    }

    public Task HandleAsync(FlowContext context, CancellationToken ct)
    {
        context.Log.Info("Max rows: {MaxRows}", _config.Value.MaxRows);
        return Task.CompletedTask;
    }
}
```

## DI Registration Methods

| Method | Description |
|--------|-------------|
| `AddHangfireToExecutionFlow(configure?)` | Full pipeline: publishing, filters, recurring jobs, state handlers |
| `AddExecutionFlowDispatcher(configure?)` | Producer-only using the `JobStorage` from DI |
| `AddExecutionFlowDispatcher(storageFactory, configure?)` | Producer-only with a separate `JobStorage` |
| `IServiceProvider.StartExecutionFlow()` | Builds ExecutionFlow now (apps without a generic host) |
| `AddExecutionFlowHosting(configure?)` | Local host without Hangfire (`ExecutionFlow.Hosting`, see [Local Hosting](Local-Hosting)) |

Use **either** `AddHangfireToExecutionFlow` **or** `AddExecutionFlowDispatcher` in one container: registering both throws, telling you which one to keep. The full setup also publishes. `ExecutionFlow.Hangfire.DependencyInjection` requires `Microsoft.Extensions.*` 6.0 or later.

### Services Registered by the Full Setup

| Service | Lifetime |
|---------|----------|
| `IEventDispatcher` | Singleton |
| `IHangfireDispatcher` | Singleton |
| `IRecurringTrigger` | Singleton |
| `IExecutionManager` | Singleton |
| `IExecutionFlowRegistry` | Singleton |
| `IJobIdGenerator` | Singleton |
| `IHangfireJobName` | Singleton |
| `ExecutionLoggerFactory` | Singleton |
| Event handlers | Transient |
| Recurring handlers | Transient |
| State handlers | Transient |
| Logger factories | Singleton |

## Hangfire Dashboard Integration

Display ExecutionFlow job names in the Hangfire Dashboard with `UseExecutionFlowJobNames(app.Services)`, as in the [full setup](#full-setup-with-di). The `IHangfireJobName` is resolved lazily on the first dashboard render, so this can be called before the service provider is fully built. An overload accepting an `IHangfireJobName` instance is available for non-DI scenarios (`setup.JobNameGenerator`).

### Job Name Resolution Order

**Event jobs** (`IHandler<TEvent>`):

1. `CustomName` from the published event (`ICustomNameEvent`, namespace `ExecutionFlow.Abstractions`), when it isn't `null` or empty. **It is never overridden**: no attribute, option or execution plan changes the name of a job whose event has a `CustomName`.
2. Hangfire's `[JobDisplayName]` on the handler's `HandleAsync` (`{0}` is the event)
3. `[DisplayName]` on the registered handler class
4. `[DisplayName]` on the event class, when the handler isn't registered in the current process (e.g. a dashboard hosted on a producer-only app)
5. `IJobIdGenerator.GenerateId(type)` for the handler type (or the event type when the handler isn't registered); the default returns the type's full name

Event handlers can't be configured through the execution plan, so the plan never names an event job.

**Recurring jobs** (`IHandler`):

1. The execution plan's `DisplayName(...)` (planner, configuration class or `GetPlanOf<T>()`)
2. `[DisplayName]` on the registered handler class
3. `IJobIdGenerator.GenerateId(type)` for the handler type — resolved from the job arguments, so the handler doesn't need to be registered in DI locally. **However, the handler's assembly must be loadable in the process**: the argument is a `System.Type` that Hangfire deserializes when reading the job. Without the assembly, the dashboard shows `Error converting value "..." to type 'System.Type'` for that recurring job.

Jobs that aren't ExecutionFlow's use `[JobDisplayName]` on their method, or, without it, `IJobIdGenerator.GenerateId` of the job's type. If the dashboard can't resolve an `IHangfireJobName`, every job keeps Hangfire's default name (`Class.Method`).

To customize naming while keeping the rules, derive from `DefaultHangfireJobName` (as `MyJobName` in [Extension Points](#extension-points)) or from `JobDisplayNameResolver` and implement `IHangfireJobName`, override `GetName`, and register it with `options.SetJobName<T>()`.

> ⚠️ **Dashboard on a producer-only app:** the process hosting the dashboard must reference the assembly that contains the handlers. The recommended way is `AddExecutionFlowDispatcher(o => o.Scan(typeof(MyHandler).Assembly))`, which also enables `[DisplayName]` resolution. Otherwise recurring jobs cannot be deserialized and the dashboard shows `Error converting value ... to type 'System.Type'`. Jobs still run normally on the consumer.
