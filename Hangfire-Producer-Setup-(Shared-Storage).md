**Hangfire provider.** This setup registers a producer-only dispatcher that uses the **same `JobStorage` already configured** with `AddHangfire()`. Use it when the Hangfire storage is already registered in DI and this service only publishes events.

## Prerequisites

The examples are the `Program.cs` of a project created with `dotnet new web` (implicit usings on):

```bash
dotnet add package ExecutionFlow.Hangfire.DependencyInjection
dotnet add package Hangfire.AspNetCore
dotnet add package Hangfire.SqlServer
```

## With DI (Default Storage)

```csharp
using ExecutionFlow.Abstractions;
using ExecutionFlow.Hangfire.DependencyInjection;
using Hangfire;

var builder = WebApplication.CreateBuilder(args);
var connectionString = builder.Configuration.GetConnectionString("hangfire");

// Hangfire storage is registered here (required)
builder.Services.AddHangfire(config => config.UseSqlServerStorage(connectionString));

// Uses the same JobStorage from AddHangfire()
builder.Services.AddExecutionFlowDispatcher(options =>
{
    options.Scan(typeof(OrderCreatedHandler).Assembly);
});

var app = builder.Build();

app.MapPost("/api/orders", (string email, decimal total, IEventDispatcher dispatcher) =>
{
    var result = dispatcher.Publish(new OrderCreatedEvent
    {
        OrderId = Guid.NewGuid().ToString(),
        CustomerEmail = email,
        Total = total
    });

    return Results.Ok(new { result.JobId, result.Enqueued });
});

// Since 2.0, producer-only hosts also get IExecutionManager
app.MapDelete("/api/jobs/{id}", (string id, IExecutionManager manager) =>
    manager.Cancel(id) ? Results.Ok() : Results.NotFound());

app.Run();

public class OrderCreatedEvent
{
    public string OrderId { get; set; }
    public string CustomerEmail { get; set; }
    public decimal Total { get; set; }
}

public class OrderCreatedHandler : IHandler<OrderCreatedEvent>
{
    public Task HandleAsync(FlowContext<OrderCreatedEvent> context, CancellationToken ct) => Task.CompletedTask;
}
```

## With DI (No Handler Scan)

When the event classes are available but you don't need to scan for handlers:

> ⚠️ Don't host the Hangfire Dashboard in a producer configured this way unless it references the handlers' assembly. See [Configuration → Hangfire Dashboard Integration](Hangfire-Configuration#hangfire-dashboard-integration).

```csharp
using ExecutionFlow.Abstractions;
using ExecutionFlow.Hangfire.DependencyInjection;
using Hangfire;

var builder = WebApplication.CreateBuilder(args);
var connectionString = builder.Configuration.GetConnectionString("hangfire");

builder.Services.AddHangfire(config => config.UseSqlServerStorage(connectionString));

// No configuration needed: just register the dispatcher
builder.Services.AddExecutionFlowDispatcher();

var app = builder.Build();

app.MapPost("/api/messages", (string from, string content, IEventDispatcher dispatcher) =>
{
    var result = dispatcher.Publish(new SendMessageEvent
    {
        From = from,
        Content = content,
        SentAt = DateTime.UtcNow
    });

    return Results.Ok(new { result.JobId, result.Enqueued });
});

app.Run();

public class SendMessageEvent
{
    public string From { get; set; }
    public string Content { get; set; }
    public DateTime SentAt { get; set; }
}
```

## Difference from Full Setup

| Feature | `AddHangfireToExecutionFlow` | `AddExecutionFlowDispatcher` |
|---------|------------------------------|------------------------------|
| Publish / Schedule events | Yes | Yes |
| Process jobs (server) | Yes | No |
| Recurring jobs registered | Yes | No |
| Lifecycle hooks (state handlers) | Yes | No |
| `IExecutionManager` | Yes | Yes (new in 2.0; cancelling fires no hooks) |
| `IRecurringTrigger` | Yes | No |
| Global filters | Yes | No |
| Handler types in DI | Yes | No |

Register only one of the two in a container: registering both throws.

## Difference from Isolated Setup

| Feature | `AddExecutionFlowDispatcher()` | `AddExecutionFlowDispatcher(_ => storage)` |
|---------|--------------------------------|---------------------------------------------|
| Storage source | Reuses `JobStorage` from DI | Uses a separate `JobStorage` instance |
| Requires `AddHangfire()` | Yes | No |
| Affects existing Hangfire | No (no filters/server) | No (completely isolated) |
