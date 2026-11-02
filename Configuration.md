## Full Setup (With DI)

```csharp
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
    // Scan for handlers
    options.Scan(typeof(MyHandler).Assembly);

    // Console logging
    options.ConfigureConsole();

    // Recurring job control
    options.GlobalRecurringAutoRun = true;
    options.DisableRecurringRetries = true;
    options.RemoveOrphanRecurringJobs = true;
    options.SetJobAutoRun<ManualOnlyHandler>(false);

    // Deduplication
    options.DeduplicationBehavior = DeduplicationBehavior.SkipIfExists;

    // Lifecycle hooks
    options.AddStateHandler<JobMonitor>();

    // Custom logger factory
    options.AddLogger<MyLoggerFactory>();
});
```

## Full Setup (Without DI)

```csharp
using ExecutionFlow.Hangfire;
using ExecutionFlow.Hangfire.Console;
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
    options.RemoveOrphanRecurringJobs = true;
    options.AddStateHandler<JobMonitor>();
});
setup.ConfigureActivator().Build();

using var server = new BackgroundJobServer();
```

## Recommended Project Layout

Put handlers in their own project (like `Examples/ExecutionFlow.Examples.Handlers`), depending only on `ExecutionFlow`, the event contracts, and abstractions — not on infrastructure (databases, Docker, external clients). Implementations live in the consumer and are injected via interfaces.

This lets both the consumer (`AddHangfireToExecutionFlow`) and the producer (`AddExecutionFlowDispatcher`, and any dashboard host) reference the handlers' assembly without pulling in the consumer's infrastructure.

## Options Reference

### HangfireOptions

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `GlobalRecurringAutoRun` | `bool` | `true` | Auto-start recurring jobs when the server starts |
| `RemoveOrphanRecurringJobs` | `bool` | `false` | Delete recurring jobs from Hangfire that are no longer registered in code |
| `DisableRecurringRetries` | `bool` | `true` | Disable automatic retries for recurring jobs |
| `DeduplicationBehavior` | `DeduplicationBehavior` | `Disabled` | How to handle duplicate `CustomId` jobs |

### Handler Registration

```csharp
// Scan an entire assembly
options.Scan(typeof(MyHandler).Assembly);

// Scan with a filter
options.Scan(typeof(MyHandler).Assembly, type =>
    type.Namespace.StartsWith("MyApp.Handlers"));

// Register a single handler
options.Add(typeof(MyHandler));
```

### Recurring Job Control

```csharp
// Disable auto-run for a specific handler
options.SetJobAutoRun<ManualOnlyHandler>(false);
options.SetJobAutoRun(typeof(ManualOnlyHandler), false);
```

### State Handlers

```csharp
options.AddStateHandler<JobMonitor>();
options.AddStateHandler(typeof(JobMonitor));
```

### Custom Job Naming

```csharp
// Custom display name resolver for Hangfire Dashboard
options.SetJobName<MyCustomJobName>();
options.SetJobName(typeof(MyCustomJobName));
```

```csharp
using ExecutionFlow.Hangfire;
using Hangfire.Common;

public class MyCustomJobName : IHangfireJobName
{
    public string GetName(Job job)
    {
        return $"[MyApp] {job.Method.Name}";
    }
}
```

### Custom Job ID Generator

```csharp
// Custom ID generator for recurring jobs
options.SetJobIdGeneratorType<MyJobIdGenerator>();
options.SetJobIdGeneratorType(typeof(MyJobIdGenerator));
```

```csharp
using ExecutionFlow.Hangfire;

public class MyJobIdGenerator : IJobIdGenerator
{
    public string GenerateId(Type handlerType)
    {
        return $"myapp:{handlerType.Name.ToLowerInvariant()}";
    }
}
```

### Custom Options

Pass custom configuration objects to handlers:

```csharp
options.AddOption(new RetryConfig { MaxRetries = 5 });
```

```csharp
using ExecutionFlow.Hangfire;

public class MyHandler : IHandler<MyEvent>
{
    private readonly IHangfireOption<RetryConfig> _config;

    public MyHandler(IHangfireOption<RetryConfig> config)
    {
        _config = config;
    }

    public async Task HandleAsync(FlowContext<MyEvent> context, CancellationToken ct)
    {
        var maxRetries = _config.Value.MaxRetries;
    }
}
```

### Custom Logger Factory

```csharp
options.AddLogger<MyLoggerFactory>();
options.AddLogger(typeof(MyLoggerFactory));
```

```csharp
using ExecutionFlow.Abstractions;

public class MyLoggerFactory : IExecutionLoggerFactory
{
    public IExecutionLogger CreateLogger(FlowParameters parameters)
    {
        return new ConsoleLogger();
    }
}

public class ConsoleLogger : IExecutionLogger
{
    public void Log(HandlerLogType level, string message, params object[] args)
    {
        var formatted = args != null && args.Length > 0
            ? string.Format(message, args)
            : message;

        Console.WriteLine($"[{level}] {formatted}");
    }
}
```

### Assembly Scan Error Handling

```csharp
options.OnTypeLoadFailure = context =>
{
    Console.WriteLine($"Warning: Failed to load types from {context.Assembly.FullName}");
    Console.WriteLine($"  Exception: {context.Exception.Message}");
    Console.WriteLine($"  Loaded {context.LoadedTypes.Count} types successfully");
};
```

## DI Registration Methods

| Method | Description |
|--------|-------------|
| `AddHangfireToExecutionFlow(configure?)` | Full pipeline: server, filters, recurring jobs, state handlers |
| `AddExecutionFlowDispatcher(configure?)` | Producer-only using existing `JobStorage` from DI |
| `AddExecutionFlowDispatcher(storageFactory, configure?)` | Producer-only with separate `JobStorage` |

## Services Registered by Full Setup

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

Display ExecutionFlow job names in the Hangfire Dashboard with the `UseExecutionFlowJobNames` extension:

```csharp
using ExecutionFlow.Hangfire;

app.UseHangfireDashboard("/hangfire",
    options: new DashboardOptions().UseExecutionFlowJobNames(app.Services));
```

The `IHangfireJobName` is resolved lazily on the first dashboard render, so this can be called before the service provider is fully built. An overload accepting an `IHangfireJobName` instance directly is available for non-DI scenarios (e.g. `setup.JobNameGenerator`).

### Job Name Resolution Order

The default `IHangfireJobName` resolves display names in this order:

**Event jobs** (queue handlers, `IHandler<TEvent>`):
1. `CustomName` from the published event (`ICustomNameEvent`), when it isn't `null` or empty. **It is never overridden**: no attribute, option or execution plan changes the name of a job whose event has a `CustomName`.
2. Hangfire's `[JobDisplayName]` on the handler's `HandleAsync` (`{0}` is the event)
3. `[DisplayName]` attribute on the registered handler class
4. `[DisplayName]` on the event class, when the handler isn't registered in the current process (e.g. a dashboard hosted on a producer-only app)
5. `IJobIdGenerator.GenerateId(type)` for the handler type (or the event type when the handler isn't registered); the default returns the type's full name

Only a `null` or empty `CustomName` lets the name fall back to step 2 and below. Event handlers can't be configured through the execution plan (`ExecutionPlanner`, `GetPlanOf<T>()`, configuration classes), so the plan never names an event job.

**Recurring jobs** (`IHandler`):
1. The execution plan's `DisplayName(...)` (planner, configuration class or `GetPlanOf<T>()`)
2. `[DisplayName]` attribute on the registered handler class
3. `IJobIdGenerator.GenerateId(type)` for the handler type — resolved from the job arguments, so the handler doesn't need to be registered in DI locally. **However, the handler's assembly must be loadable in the process**: the argument is a `System.Type` that Hangfire deserializes when reading the job. Without the assembly, the dashboard shows `Error converting value "..." to type 'System.Type'` for that recurring job.

> **Dashboard on a producer-only app:** the process hosting the dashboard must reference the assembly that contains the handlers. The recommended way is `AddExecutionFlowDispatcher(o => o.Scan(typeof(MyHandler).Assembly))`, which also enables `[DisplayName]` resolution. Otherwise recurring jobs cannot be deserialized and the dashboard shows `Error converting value ... to type 'System.Type'`. Jobs still run normally on the consumer.

## Using Both Registration Methods Together

`AddHangfireToExecutionFlow` and `AddExecutionFlowDispatcher` can coexist in the same container (e.g. consuming from one storage while publishing to another). The producer-only registration uses `TryAdd` semantics for shared services (`IExecutionFlowRegistry`, `IHangfireJobName`, `IJobIdGenerator`), so the full setup — the one that knows the handlers — always wins regardless of registration order. Job execution and dashboard naming are internally bound to the setup that configured them and are not affected by other registry registrations in the container.
