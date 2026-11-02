This setup registers a producer-only dispatcher that uses the **same `JobStorage` already configured** via `AddHangfire()`. Use this when the Hangfire storage is already registered in DI and you only need to publish events from this service.

## With DI (Default Storage)

```csharp
using ExecutionFlow.Abstractions;
using ExecutionFlow.Hangfire.DependencyInjection;
using Hangfire;

var builder = WebApplication.CreateBuilder(args);

// Hangfire storage is registered here (required)
builder.Services.AddHangfire(config =>
    config.UseSqlServerStorage(
        builder.Configuration.GetConnectionString("hangfire")));

// Uses the same JobStorage from AddHangfire()
builder.Services.AddExecutionFlowDispatcher(options =>
{
    options.Scan(typeof(OrderCreatedHandler).Assembly);
});

var app = builder.Build();

app.MapPost("/api/orders", (CreateOrderRequest request, IEventDispatcher dispatcher) =>
{
    var result = dispatcher.Publish(new OrderCreatedEvent
    {
        OrderId = Guid.NewGuid().ToString(),
        CustomerEmail = request.Email,
        Total = request.Total
    });

    return Results.Ok(new { result.JobId, result.Enqueued });
});

app.Run();
```

## With DI (No Handler Scan)

When the event classes are available but you don't need to scan for handlers:

> ⚠️ Don't host the Hangfire Dashboard in a producer configured this way unless it references the handlers' assembly. See [Configuration → Hangfire Dashboard Integration](Configuration#hangfire-dashboard-integration).

```csharp
using ExecutionFlow.Abstractions;
using ExecutionFlow.Hangfire.DependencyInjection;
using Hangfire;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddHangfire(config =>
    config.UseSqlServerStorage(
        builder.Configuration.GetConnectionString("hangfire")));

// No configuration needed - just register the dispatcher
builder.Services.AddExecutionFlowDispatcher();

var app = builder.Build();

app.MapPost("/api/messages", (MessageRequest req, IEventDispatcher dispatcher) =>
{
    var result = dispatcher.Publish(new SendMessageEvent
    {
        From = req.From,
        Content = req.Content,
        SentAt = DateTime.UtcNow
    });

    return Results.Ok(new { result.JobId, result.Enqueued });
});

app.Run();
```

## Difference from Full Setup

| Feature | `AddHangfireToExecutionFlow` | `AddExecutionFlowDispatcher` |
|---------|------------------------------|------------------------------|
| Publish / Schedule events | Yes | Yes |
| Process jobs (server) | Yes | No |
| Recurring jobs registered | Yes | No |
| Lifecycle hooks (state handlers) | Yes | No |
| `IExecutionManager` | Yes | No |
| `IRecurringTrigger` | Yes | No |
| Global filters | Yes | No |
| Handler types in DI | Yes | No |

## Difference from Isolated Setup

| Feature | `AddExecutionFlowDispatcher()` | `AddExecutionFlowDispatcher(_ => storage)` |
|---------|--------------------------------|---------------------------------------------|
| Storage source | Reuses `JobStorage` from DI | Uses a separate `JobStorage` instance |
| Requires `AddHangfire()` | Yes | No |
| Affects existing Hangfire | No (no filters/server) | No (completely isolated) |
