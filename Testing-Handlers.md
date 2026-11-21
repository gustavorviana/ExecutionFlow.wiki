Handlers depend only on the core `ExecutionFlow` package, so they can be unit tested without Hangfire, storage or a host. Build a `FlowContext` with `FlowContextBuilder`, call `HandleAsync`, and assert on the result, the logs and the calls to your dependencies.

## Contents

- [Prerequisites](#prerequisites)
- [Test an event handler](#test-an-event-handler)
- [Assert on what the handler logged](#assert-on-what-the-handler-logged)
- [Test a recurring handler and the attempt number](#test-a-recurring-handler-and-the-attempt-number)
- [Test code that publishes events](#test-code-that-publishes-events)
- [Test the execution plan](#test-the-execution-plan)
- [FlowContextBuilder reference](#flowcontextbuilder-reference)

## Prerequisites

The examples are `.cs` files in an xUnit test project that references the project with your handlers:

```bash
dotnet new xunit
dotnet add package ExecutionFlow
dotnet add package NSubstitute
```

## Test an event handler

`FlowContextBuilder` takes an `ExecutionLoggerFactory`. Pass one with no factories when the test doesn't care about logs: `context.Log` then writes nowhere.

```csharp
using ExecutionFlow.Abstractions;
using NSubstitute;
using Xunit;

public class SendEmailEvent
{
    public string To { get; set; }
}

public interface IEmailService
{
    Task SendAsync(string to, CancellationToken ct);
}

public class SendEmailHandler : IHandler<SendEmailEvent>
{
    private readonly IEmailService _emailService;

    public SendEmailHandler(IEmailService emailService) => _emailService = emailService;

    public Task HandleAsync(FlowContext<SendEmailEvent> context, CancellationToken ct) =>
        _emailService.SendAsync(context.Event.To, ct);
}

public class SendEmailHandlerTests
{
    [Fact]
    public async Task HandleAsync_SendsEmail_ToTheEventRecipient()
    {
        var emailService = Substitute.For<IEmailService>();
        var handler = new SendEmailHandler(emailService);
        var context = new FlowContextBuilder(new ExecutionLoggerFactory(Array.Empty<IExecutionLoggerFactory>()))
            .Build(new SendEmailEvent { To = "user@mail.com" }, _ => { });

        await handler.HandleAsync(context, CancellationToken.None);

        await emailService.Received(1).SendAsync("user@mail.com", Arg.Any<CancellationToken>());
    }
}
```

The second argument of `Build<TEvent>` is called by the obsolete `SetCustomId`; pass `_ => { }`.

## Assert on what the handler logged

Register a logger factory that keeps the lines in memory. Each line has the level, the template and its arguments, so assert on the template, not on a formatted string:

```csharp
using ExecutionFlow.Abstractions;
using Xunit;

public class ImportEvent
{
    public int Total { get; set; }
}

public class ImportHandler : IHandler<ImportEvent>
{
    public Task HandleAsync(FlowContext<ImportEvent> context, CancellationToken ct)
    {
        if (context.Event.Total == 0)
            context.Log.Warning("Nothing to import");
        else
            context.Log.Success("Imported {Total} records", context.Event.Total);
        return Task.CompletedTask;
    }
}

public record LogLine(HandlerLogType Level, string Message, object[] Args);

public class InMemoryLoggerFactory : IExecutionLoggerFactory, IExecutionLogger
{
    public List<LogLine> Lines { get; } = new List<LogLine>();

    public IExecutionLogger CreateLogger(FlowParameters parameters) => this;

    public void Log(HandlerLogType level, string message, params object[] args) =>
        Lines.Add(new LogLine(level, message, args));
}

public class ImportHandlerTests
{
    [Fact]
    public async Task HandleAsync_LogsSuccess_WhenThereAreRecords()
    {
        var logs = new InMemoryLoggerFactory();
        var context = new FlowContextBuilder(new ExecutionLoggerFactory(new IExecutionLoggerFactory[] { logs }))
            .Build(new ImportEvent { Total = 3 }, _ => { });

        await new ImportHandler().HandleAsync(context, CancellationToken.None);

        var line = Assert.Single(logs.Lines);
        Assert.Equal(HandlerLogType.Success, line.Level);
        Assert.Equal("Imported {Total} records", line.Message);
        Assert.Equal(new object[] { 3 }, line.Args);
    }
}
```

## Test a recurring handler and the attempt number

`Build()` (no event) creates the context of a recurring handler. `SetJob` sets `JobId` and `AttemptNumber`, to test behavior that depends on retries; `Add` puts values in `Parameters`:

```csharp
using ExecutionFlow.Abstractions;
using ExecutionFlow.Attributes;
using Xunit;

[Recurring("*/5 * * * *")]
public class SyncHandler : IHandler
{
    public bool UsedFallback { get; private set; }

    public Task HandleAsync(FlowContext context, CancellationToken ct)
    {
        UsedFallback = context.AttemptNumber > 1;   // retries use the slower, safer path
        return Task.CompletedTask;
    }
}

public class SyncHandlerTests
{
    [Fact]
    public async Task HandleAsync_UsesFallback_OnRetry()
    {
        var context = new FlowContextBuilder(new ExecutionLoggerFactory(Array.Empty<IExecutionLoggerFactory>()))
            .SetJob("42", attemptNumber: 2)
            .Add("CorrelationId", "abc")
            .Build();
        var handler = new SyncHandler();

        await handler.HandleAsync(context, CancellationToken.None);

        Assert.True(handler.UsedFallback);
        Assert.Equal("42", context.JobId);
        Assert.Equal("abc", context.Parameters["CorrelationId"]);
    }
}
```

A builder builds one context: a second `Build` throws `InvalidOperationException`. Create a new builder per test.

## Test code that publishes events

`IEventDispatcher` and `IExecutionManager` are interfaces, so substitute them. `PublishResult` has a public constructor for the return value:

```csharp
using ExecutionFlow.Abstractions;
using NSubstitute;
using Xunit;

public class OrderPlacedEvent
{
    public string OrderId { get; set; }
}

public class OrderService
{
    private readonly IEventDispatcher _dispatcher;

    public OrderService(IEventDispatcher dispatcher) => _dispatcher = dispatcher;

    public bool Place(string orderId) => _dispatcher.Publish(new OrderPlacedEvent { OrderId = orderId }).Enqueued;
}

public class OrderServiceTests
{
    [Fact]
    public void Place_PublishesOrderPlaced_WithTheOrderId()
    {
        var dispatcher = Substitute.For<IEventDispatcher>();
        dispatcher.Publish(Arg.Any<OrderPlacedEvent>()).Returns(new PublishResult("job-1", true));

        var placed = new OrderService(dispatcher).Place("ORD-1");

        Assert.True(placed);
        dispatcher.Received(1).Publish(Arg.Is<OrderPlacedEvent>(e => e.OrderId == "ORD-1"));
    }
}
```

## Test the execution plan

`ExecutionPlanner.Build()` needs no host, container or storage, so a test can check that the plan is valid and in the expected order. An invalid plan throws `InvalidOperationException`, the same error the app would get at startup:

```csharp
using ExecutionFlow.Abstractions;
using ExecutionFlow.Attributes;
using Xunit;

[Recurring("*/10 * * * *")]
public class CategorySyncHandler : IHandler
{
    public Task HandleAsync(FlowContext context, CancellationToken ct) => Task.CompletedTask;
}

public class ProductSyncHandler : IHandler
{
    public Task HandleAsync(FlowContext context, CancellationToken ct) => Task.CompletedTask;
}

public class ExecutionPlanTests
{
    [Fact]
    public void Build_PutsPrerequisitesFirst()
    {
        var planner = new ExecutionPlanner();
        planner.Add<ProductSyncHandler>().DependsOn<CategorySyncHandler>();
        planner.Add<CategorySyncHandler>();

        var plan = planner.Build();

        Assert.Equal(new[] { typeof(CategorySyncHandler), typeof(ProductSyncHandler) },
            plan.Steps.Select(s => s.HandlerType));
    }

    [Fact]
    public void Build_Throws_WhenAPrerequisiteIsMissing()
    {
        var planner = new ExecutionPlanner();
        planner.Add<ProductSyncHandler>().DependsOn<CategorySyncHandler>();

        Assert.Throws<InvalidOperationException>(() => planner.Build());
    }
}
```

## FlowContextBuilder reference

| Member | Description |
|---|---|
| `FlowContextBuilder(ExecutionLoggerFactory)` | Creates a builder; the factory creates `context.Log` |
| `SetJob(string jobId, int attemptNumber)` | Sets `JobId` and `AttemptNumber` (≥ 1; default 1) |
| `SetHandler(Type handlerType, Type eventType = null)` | Sets the handler and event types seen by `IExecutionLoggerContextFactory` |
| `Add(string key, object value)` | Adds a parameter the handler can change |
| `AddReadOnly(string key, object value)` | Adds a parameter the handler can't change |
| `Build<TEvent>(TEvent, Action<string>)` | Builds a `FlowContext<TEvent>` for an event handler |
| `Build()` | Builds a `FlowContext` for a recurring handler |

Every method throws `InvalidOperationException` after the context is built.
