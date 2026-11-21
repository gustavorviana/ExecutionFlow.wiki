ExecutionFlow is a lightweight .NET framework for background work: handlers, recurring schedules (cron or intervals down to one second), execution plans with dependencies between jobs, overlap control, lifecycle hooks, and built-in logging.

You write handlers against a **dependency-free core**, and a **provider** runs them. The core is the base: it defines handlers, schedules, plans, dispatching, hooks and logging. Providers implement it on top of an execution engine. Two providers exist today:

- **Hangfire** (`ExecutionFlow.Hangfire`): persistent queues, retries, distributed workers and the dashboard.
- **Local host** (`ExecutionFlow.Hosting`): recurring handlers inside the .NET Generic Host, without storage.

Handlers don't change when you switch providers or when new providers are added. See [Architecture and Providers](Architecture-and-Providers) for what each provider supports.

> 💡 **Upgrading from 1.x?** Start with [Migrating from 1.x to 2.0](Migrating-from-1.x-to-2.0).

## Packages

| Package | Layer | Description |
|---|---|---|
| `ExecutionFlow` | Core | Handlers, attributes, execution plan, dispatching and hook contracts. No external dependencies |
| `ExecutionFlow.Extensions.Logging` | Core bridge | Sends `context.Log` to `ILogger`, with any provider (new in 2.0) |
| `ExecutionFlow.Hangfire` | Hangfire provider | Dispatching, filters, execution manager |
| `ExecutionFlow.Hangfire.DependencyInjection` | Hangfire provider | Microsoft DI registration |
| `ExecutionFlow.Hangfire.Console` | Hangfire provider | Dashboard console logging and progress bars |
| `ExecutionFlow.Hosting` | Local host provider | Recurring handlers in the Generic Host (new in 2.0) |

## Pages

**Start here**

- [Getting Started](Getting-Started): tutorial, first jobs in a few minutes
- [Architecture and Providers](Architecture-and-Providers): the core, the providers, and what each one supports
- [Migrating from 1.x to 2.0](Migrating-from-1.x-to-2.0)

**Core (every provider)**

- [Handlers](Handlers)
- [Recurring Jobs](Recurring-Jobs): cron, intervals, time zones, overlap
- [Execution Plan](Execution-Plan): dependencies between recurring handlers, handler configuration classes
- [Dispatching Events](Dispatching-Events): publish, schedule, custom ID, ID format, deduplication
- [Flow Context & Parameters](Flow-Context-&-Parameters)
- [Lifecycle Hooks](Lifecycle-Hooks)
- [Execution Manager](Execution-Manager)
- [Logging](Logging): message templates, `ILogger`, custom loggers
- [Testing Handlers](Testing-Handlers)

**Hangfire provider**

- [Hangfire Configuration](Hangfire-Configuration): setup, options, extension points, dashboard
- [Hangfire Consumer Setup](Hangfire-Consumer-Setup)
- [Hangfire Producer Setup (Shared Storage)](Hangfire-Producer-Setup-(Shared-Storage))
- [Hangfire Producer Setup (Isolated)](Hangfire-Producer-Setup-(Isolated))
- [Hangfire Console](Hangfire-Console): dashboard console and progress bars

**Local host provider**

- [Local Hosting](Local-Hosting)
