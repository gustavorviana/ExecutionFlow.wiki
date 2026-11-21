ExecutionFlow is a lightweight .NET framework for background jobs: handlers, recurring schedules (cron or intervals down to one second), execution plans with dependencies between jobs, overlap control, lifecycle hooks, and built-in logging.

You write handlers against a dependency-free core and choose where they run: **Hangfire** (persistent queues, retries, distributed workers, dashboard) or the **.NET Generic Host** (recurring handlers inside your app, without Hangfire or storage).

> 💡 **Upgrading from 1.x?** Start with [Migrating from 1.x to 2.0](Migrating-from-1.x-to-2.0).

## Packages

| Package | Description |
|---|---|
| `ExecutionFlow` | Core abstractions, no external dependencies |
| `ExecutionFlow.Hangfire` | Hangfire integration: dispatching, filters, execution manager |
| `ExecutionFlow.Hangfire.DependencyInjection` | Microsoft DI extensions |
| `ExecutionFlow.Hangfire.Console` | Console logging and progress bars (Hangfire.Console) |
| `ExecutionFlow.Extensions.Logging` | Sends `context.Log` to `ILogger` (new in 2.0) |
| `ExecutionFlow.Hosting` | Recurring handlers in the Generic Host, without Hangfire (new in 2.0) |

## Pages

**Getting started**

- [Handlers](Handlers)
- [Configuration](Configuration)
- [Migrating from 1.x to 2.0](Migrating-from-1.x-to-2.0)

**Setups**

- [Consumer-Only Setup](Consumer‐Only-Setup)
- [Producer-Only Setup (Shared Hangfire)](Producer‐Only-Setup-(Shared-Hangfire))
- [Producer-Only Setup (Isolated)](Producer‐Only-Setup-(Isolated))
- [Local Hosting](Local-Hosting): without Hangfire

**Features**

- [Dispatching Events](Dispatching-Events): publish, schedule, custom ID, ID format, deduplication
- [Recurring Jobs](Recurring-Jobs): cron, intervals, seconds, time zones, overlap
- [Execution Plan](Execution-Plan): dependencies between recurring handlers, handler configuration classes
- [Lifecycle Hooks](Lifecycle-Hooks)
- [Execution Manager](Execution-Manager)
- [Flow Context & Parameters](Flow-Context-&-Parameters)
- [Console Logging & Progress Bars](Console-Logging-&-Progress-Bars): also `ILogger` and custom loggers
