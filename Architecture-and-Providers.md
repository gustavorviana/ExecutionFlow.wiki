This page explains how ExecutionFlow is built, why the core has no dependencies, and how to choose where your handlers run. For step-by-step instructions, see [Getting Started](Getting-Started).

## Contents

- [The core and the providers](#the-core-and-the-providers)
- [Provider support](#provider-support)
- [Why the core has no dependencies](#why-the-core-has-no-dependencies)
- [How a provider runs a handler](#how-a-provider-runs-a-handler)
- [One plan, two providers](#one-plan-two-providers)
- [Choosing a provider](#choosing-a-provider)
- [Using both providers in one app](#using-both-providers-in-one-app)
- [Producers and consumers](#producers-and-consumers)

## The core and the providers

ExecutionFlow has two layers:

| Layer | Packages | What it holds |
|---|---|---|
| Core | `ExecutionFlow` | Handler contracts (`IHandler`, `IHandler<TEvent>`, `FlowContext`), attributes (`[Recurring]`, `[RecurringInterval]`, `[NoOverlap]`, `[DependsOn]`, ...), the execution plan (`ExecutionPlanner`, `HandlerBuilder<T>`), dispatching and management contracts (`IEventDispatcher`, `IExecutionManager`), hook and logger contracts |
| Providers | `ExecutionFlow.Hangfire` (+ `.DependencyInjection`, `.Console`), `ExecutionFlow.Hosting` | How handlers are stored, scheduled, retried and run |
| Bridges | `ExecutionFlow.Extensions.Logging` | Sends `context.Log` to `ILogger`, for any provider |

The core describes **what** runs and **when**. A provider decides **how**. Handlers reference only the core, so the same handler class runs in any provider without changes. Hangfire and the local host are the providers available today; the core is the base, and more providers can be added on top of it without touching handlers.

## Provider support

Each core contract is implemented by the providers that can support it:

| Core feature | Hangfire | Local host |
|---|---|---|
| Recurring handlers (`IHandler`), `[Recurring]`, `[RecurringInterval]` | Yes | Yes |
| Event handlers (`IHandler<TEvent>`), `IEventDispatcher` | Yes | No |
| Custom ID (`ICustomIdEvent`), custom name (`ICustomNameEvent`) | Yes | — (no events) |
| Deduplication (`DeduplicationBehavior`, `[Deduplication]`) | Yes | — (no events) |
| Execution plan, `[DependsOn]`, `[DependentRun]` | Yes | Yes |
| `[NoOverlap]`, time zones, enabled/disabled handlers | Yes | Yes |
| Lifecycle hooks (`IOnSucceeded`, `IOnFailed`, ...) | Yes | No |
| `IExecutionManager` | Yes | No |
| `context.Log`, `ILogger`, custom loggers | Yes | Yes |

Features only one provider has (Hangfire's dashboard, queues, retries and console; the local host's `RunOnce` and `IntervalFromEnd`) live in that provider's package.

## Why the core has no dependencies

The handler project is the one every other project references: the consumer that runs jobs, the producer that publishes them, and any app that hosts the dashboard. If the core depended on Hangfire, each of them would pull Hangfire and its storage packages, even a producer that only publishes. Keeping the core dependency-free means:

- a handler project can be shared by producers and consumers without dragging infrastructure along (see [Configuration → Recommended Project Layout](Hangfire-Configuration#recommended-project-layout));
- handlers are unit tested with nothing but the core (see [Testing Handlers](Testing-Handlers));
- a new provider can be added without changing handlers. `ExecutionFlow.Hosting` was added in 2.0 this way, and it's how future providers will be added.

Types that used to live in the Hangfire package for no Hangfire reason, such as `DeduplicationBehavior` and `ICustomNameEvent`, moved to the core in 2.0 for the same reason (see [Migrating from 1.x to 2.0](Migrating-from-1.x-to-2.0#step-3-fix-moved-namespaces)).

## How a provider runs a handler

Every provider does the same steps for a run:

1. Resolve the handler from DI (handlers are transient).
2. Build a `FlowContext` with the event (for event handlers), the job ID, the attempt number and the parameters.
3. Create the loggers from every registered `IExecutionLoggerFactory`, isolated so a failing logger never fails the job.
4. Call `HandleAsync` with the provider's cancellation token.

What differs is everything around those steps:

| | Hangfire | Local host |
|---|---|---|
| Where jobs wait | Persistent storage (SQL Server, Redis, ...) | Nowhere: runs happen in memory, at the scheduled time |
| Retries | Hangfire's retry policy (`[AutomaticRetry]`) | None: a failing run is logged and the next occurrence runs |
| Several processes | Share the work through the storage | Each process runs its own schedules |
| Event handlers | Yes (`Publish`, `Schedule`) | No: only recurring handlers |
| Lifecycle hooks, execution manager, dashboard | Yes | No |
| Minimum interval | The scheduler polling interval (15 s by default) | 1 s |

## One plan, two providers

The [execution plan](Execution-Plan) is built and validated by the core: `ExecutionPlanner.Build()` needs no host or storage, and it fails on cycles and missing prerequisites before anything runs. Each provider then enforces the same rule, a dependent runs only after every prerequisite completed a new cycle, in its own way:

- Hangfire keeps the cycles in the job storage under a distributed lock, so every server sharing the storage agrees, and a restart keeps them.
- The local host keeps them in memory, so they start from zero on every start.

This is why the plan, the attributes and the `HandlerBuilder<T>` methods live in the core, while extensions that only make sense in one provider (`Queue`, `AutomaticRetry` for Hangfire; `IntervalFromEnd`, `SkipWhenOverlapping` for the local host) are extension methods in the provider packages. They store their values with `HandlerBuilder.HasSetting`, and only their provider reads them.

## Choosing a provider

| You need | Use |
|---|---|
| To publish events from an API and process them elsewhere | Hangfire |
| Retries, a dashboard, job history | Hangfire |
| Several instances sharing the work | Hangfire |
| Recurring work inside a service or console app, without a database | Local host |
| Intervals below 15 seconds, to the second | Local host |
| A one-off run of every handler (a scheduled task, a CI step) | Local host with `RunOnce` |

## Using both providers in one app

An app can register both providers. Each provider's options have their own registrations and their own plan, so split the handlers between them. A handler registered in both runs in both.

```csharp
using ExecutionFlow.Abstractions;
using ExecutionFlow.Attributes;
using ExecutionFlow.Hangfire.DependencyInjection;
using ExecutionFlow.Hosting;
using Hangfire;

var builder = WebApplication.CreateBuilder(args);
var connectionString = builder.Configuration.GetConnectionString("hangfire");

builder.Services.AddHangfire(config => config.UseSqlServerStorage(connectionString));
builder.Services.AddHangfireServer();

// Durable jobs: retries and history in Hangfire
builder.Services.AddHangfireToExecutionFlow(options =>
    options.Scan(typeof(Program).Assembly, t => t.Namespace == "MyApp.Durable"));

// Fast, in-process recurring work
builder.Services.AddExecutionFlowHosting(options =>
    options.Scan(typeof(Program).Assembly, t => t.Namespace == "MyApp.Local"));

builder.Build().Run();

namespace MyApp.Durable
{
    [Recurring("0 2 * * *")]
    public class NightlyBillingHandler : IHandler
    {
        public Task HandleAsync(FlowContext context, CancellationToken ct) => Task.CompletedTask;
    }
}

namespace MyApp.Local
{
    [RecurringInterval("00:00:02")]
    public class CacheRefreshHandler : IHandler
    {
        public Task HandleAsync(FlowContext context, CancellationToken ct) => Task.CompletedTask;
    }
}
```

## Producers and consumers

With Hangfire, the app that publishes a job doesn't have to be the one that runs it. The storage is the contract between them: a **producer** (`AddExecutionFlowDispatcher`) only writes jobs, a **consumer** (`AddHangfireToExecutionFlow` with a server) runs them. Hooks run where the state change happens, so a producer fires none. Only one full setup can be active per process, because Hangfire's filters and job activator are process-wide; producer-only setups are unlimited, which is why the isolated producer can publish to a second storage without touching the first. See [Hangfire Consumer Setup](Hangfire-Consumer-Setup) and [Hangfire Producer Setup (Isolated)](Hangfire-Producer-Setup-(Isolated)).

The repository's `Examples/` folder has runnable producer, consumer, local host and .NET Aspire setups.
