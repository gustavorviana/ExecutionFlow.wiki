## Table of Contents

- [Overview](#overview)
- [ThrottleRetryHandler](#throttleretryhandler)
  - [Default Retryable Status Codes](#default-retryable-status-codes)
  - [Retry-After Header (RFC 9110)](#retry-after-header-rfc-9110)
- [Delay Strategies](#delay-strategies)
  - [ExponentialBackoff](#exponentialbackoff)
  - [Jitter](#jitter)
  - [Retry-After Takes Precedence](#retry-after-takes-precedence)
- [MaxDelay Cap](#maxdelay-cap)
- [Configuration Options](#configuration-options)
- [Usage Examples](#usage-examples)
  - [Basic Setup](#basic-setup)
  - [Custom Configuration](#custom-configuration)
  - [Custom Status Codes](#custom-status-codes)
  - [With Dependency Injection](#with-dependency-injection)
- [Integration with HttpApiClientSettings](#integration-with-httpapiclientsettings)
- [ThrottleRecoveryHandler vs ThrottleRetryHandler](#throttlerecoveryhandler-vs-throttleretryhandler)
- [References](#references)

## Overview

JanusRequest provides built-in retry handling for transient HTTP errors through the `ThrottleRetryHandler` class. It implements the `IHttpRecoveryHandler` interface and integrates directly into the `HttpApiClient` pipeline via `HttpApiClientSettings.SetHandlers()`.

When the client receives a retryable response, the handler automatically waits and resends the request up to a configurable number of times. The wait duration is determined either by the server's `Retry-After` header or by a configurable delay strategy (exponential backoff or jitter).

## ThrottleRetryHandler

`ThrottleRetryHandler` is the primary retry handler. It lives in the `JanusRequest.HttpHandlers` namespace and implements `IHttpRecoveryHandler`.

### Default Retryable Status Codes

By default, the handler retries on these HTTP status codes:

| Status Code | Name                | Typical Cause |
|-------------|---------------------|---------------|
| 408         | Request Timeout     | Server timed out waiting for the request |
| 429         | Too Many Requests   | Rate limiting / throttling |
| 503         | Service Unavailable | Server temporarily overloaded or in maintenance |
| 504         | Gateway Timeout     | Upstream server did not respond in time |

Any other status code passes through to the error handler without retrying.

### Retry-After Header (RFC 9110)

The handler parses the `Retry-After` header per [RFC 9110 Section 10.2.3](https://httpwg.org/specs/rfc9110.html#field.retry-after). Two formats are supported:

1. **delay-seconds** -- a non-negative integer representing seconds to wait (e.g., `Retry-After: 120`).
2. **HTTP-date** -- an IMF-fixdate timestamp (e.g., `Retry-After: Fri, 31 Dec 2025 23:59:59 GMT`). The handler computes the difference from `DateTime.UtcNow`. If the date is in the past, the delay is zero.

Supported date formats:

- IMF-fixdate (preferred): `ddd, dd MMM yyyy HH:mm:ss 'GMT'`
- Obsolete RFC 850: `dddd, dd-MMM-yy HH:mm:ss 'GMT'`
- ANSI C `asctime()` variants

If the header is missing, empty, or unparseable, the handler falls back to the configured delay strategy.

## Delay Strategies

The `RetryDelayStrategy` enum controls how wait times are computed **when no Retry-After header is present**.

### ExponentialBackoff

```
delay = baseDelay * 2^(attempt - 1)
```

With `BaseDelaySeconds = 1`:

| Attempt | Delay |
|---------|-------|
| 1       | 1s    |
| 2       | 2s    |
| 3       | 4s    |
| 4       | 8s    |
| 5       | 16s   |

Best for controlled, predictable back-pressure where you want deterministic retry intervals.

### Jitter

```
delay = baseDelay * 2^(attempt - 1) * random(0.5, 1.5)
```

Applies exponential backoff first, then multiplies by a random factor between 0.5 (inclusive) and 1.5 (exclusive). This spreads retries across time to avoid the **thundering herd** problem.

With `BaseDelaySeconds = 10`:

| Attempt | Min Delay | Max Delay |
|---------|-----------|-----------|
| 1       | 5s        | 15s       |
| 2       | 10s       | 30s       |
| 3       | 20s       | 60s       |

Best for high-concurrency scenarios where many clients may retry simultaneously.

### Retry-After Takes Precedence

> **Important:** When a `Retry-After` header is present in the response, its value is used **directly** as the delay. No exponential backoff or jitter is applied. The configured delay strategy only kicks in when there is no `Retry-After` header.

This respects the server's explicit instruction about how long to wait.

## MaxDelay Cap

All computed delays (whether from the strategy or from `Retry-After`) are capped at `MaxDelaySeconds`. This prevents excessively long waits when, for example, a server sends a very large `Retry-After` value.

```
finalDelay = min(computedDelay, MaxDelaySeconds)
```

Negative delays are also clamped to zero.

## Configuration Options

| Property           | Type                  | Default                | Description |
|--------------------|-----------------------|------------------------|-------------|
| `MaxRetries`       | `int`                 | `3`                    | Maximum retry attempts before giving up. Must be at least 1. |
| `BaseDelaySeconds` | `double`              | `1.0`                  | Base delay in seconds used when no Retry-After header is present. Must be positive. |
| `MaxDelaySeconds`  | `double`              | `60.0`                 | Maximum delay cap in seconds between retries. Must be positive. |
| `DelayStrategy`    | `RetryDelayStrategy`  | `ExponentialBackoff`   | Strategy for computing delays: `ExponentialBackoff` or `Jitter`. |
| Status codes       | `IEnumerable<int>`    | `408, 429, 503, 504`  | HTTP status codes that trigger retries. Passed via constructor overload. |

All validation is enforced at construction time. Invalid values throw `ArgumentOutOfRangeException`.

## Usage Examples

### Basic Setup

Default configuration: 3 retries, 1s base delay, 60s max delay, exponential backoff, status codes 408/429/503/504.

```csharp
using JanusRequest;
using JanusRequest.HttpHandlers;

var settings = new HttpApiClientSettings();
settings.SetHandlers(
    new ThrottleRetryHandler(),
    new HttpErrorHandler()
);

var client = new HttpApiClient("https://api.example.com")
{
    Settings = settings
};

// All requests through this client now retry on transient errors automatically.
var response = await client.GetAsync<MyResponse>("/resource");
```

### Custom Configuration

5 retries, 2s base delay, 120s max delay, jitter strategy.

```csharp
using JanusRequest;
using JanusRequest.HttpHandlers;

var retryHandler = new ThrottleRetryHandler(
    maxRetries: 5,
    baseDelaySeconds: 2.0,
    maxDelaySeconds: 120.0,
    delayStrategy: RetryDelayStrategy.Jitter
);

var settings = new HttpApiClientSettings();
settings.SetHandlers(retryHandler, new HttpErrorHandler());

var client = new HttpApiClient("https://api.example.com")
{
    Settings = settings
};
```

### Custom Status Codes

Retry only on 500 and 502 instead of the default set.

```csharp
using JanusRequest;
using JanusRequest.HttpHandlers;

var retryHandler = new ThrottleRetryHandler(
    maxRetries: 3,
    baseDelaySeconds: 1.0,
    maxDelaySeconds: 60.0,
    delayStrategy: RetryDelayStrategy.ExponentialBackoff,
    retryStatusCodes: new[] { 500, 502 }
);

var settings = new HttpApiClientSettings();
settings.SetHandlers(retryHandler, new HttpErrorHandler());

var client = new HttpApiClient("https://api.example.com")
{
    Settings = settings
};
```

### With Dependency Injection

Using `JanusRequest.Extensions.DependencyInjection`:

```csharp
// dotnet add package JanusRequest.Extensions.DependencyInjection

using JanusRequest;
using JanusRequest.Extensions.DependencyInjection;
using JanusRequest.HttpHandlers;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddJanusRequestClient(settings =>
{
    settings.SetHandlers(
        new ThrottleRetryHandler(
            maxRetries: 5,
            baseDelaySeconds: 2.0,
            maxDelaySeconds: 30.0,
            delayStrategy: RetryDelayStrategy.Jitter
        ),
        new HttpErrorHandler()
    );
});

var app = builder.Build();
```

Then inject `IHttpApiClient` or `HttpApiClient` into your services:

```csharp
using JanusRequest;

public class MyService
{
    private readonly IHttpApiClient _client;

    public MyService(IHttpApiClient client)
    {
        _client = client;
    }

    public async Task<MyResponse> GetResourceAsync()
    {
        // Retries are handled transparently by the pipeline.
        var result = await _client.GetAsync<MyResponse>("/resource");
        return result.Data;
    }
}
```

## Integration with HttpApiClientSettings

The retry handler plugs into the `HttpApiClient` pipeline through `HttpApiClientSettings.SetHandlers()`. This method accepts any combination of `IHttpHandlerBase` implementations.

The pipeline works as follows:

1. `HttpApiClient` sends the request.
2. If the response is successful, it is returned immediately.
3. If not, the client checks registered handlers via `TryGetHandler<IHttpRecoveryHandler>()`.
4. If a recovery handler matches (its `CanHandle()` returns `true`), `RecoverAsync()` is called.
5. The recovery handler retries the request according to its strategy.
6. If no recovery handler matches, the response falls through to `TryGetHandler<HttpErrorHandler>()` for error mapping.

> **Important:** Handler order in `SetHandlers()` matters. The first matching handler for each type wins. Always register `ThrottleRetryHandler` (recovery) alongside `HttpErrorHandler` (error mapping) so that retryable responses are retried before non-retryable ones are mapped to exceptions.

```csharp
settings.SetHandlers(
    new ThrottleRetryHandler(),  // IHttpRecoveryHandler -- handles 408, 429, 503, 504
    new HttpErrorHandler()       // HttpErrorHandler     -- handles all non-success
);
```

Because `IHttpRecoveryHandler` and `HttpErrorHandler` are resolved by different generic type parameters, both can coexist. A 429 response will be handled by `ThrottleRetryHandler` for recovery first. A 400 response, which `ThrottleRetryHandler` does not match, will skip recovery and reach `HttpErrorHandler`.

## ThrottleRecoveryHandler vs ThrottleRetryHandler

JanusRequest includes two handlers for throttling scenarios. They serve different purposes:

| Feature | `ThrottleRecoveryHandler` | `ThrottleRetryHandler` |
|---------|--------------------------|----------------------|
| Status codes | 429 only | 408, 429, 503, 504 (configurable) |
| Retry count | Single retry | Configurable (default: 3) |
| Delay source | `Retry-After` header only | `Retry-After` header or computed strategy |
| Delay strategy | None (uses header value directly) | Exponential backoff or jitter |
| MaxDelay cap | No | Yes |
| Custom status codes | No | Yes |
| Use case | Simple 429 recovery with server-provided delay | Full-featured retry with configurable strategies |

**`ThrottleRecoveryHandler`** is a lightweight, single-retry handler for simple rate-limiting scenarios. It reads the `Retry-After` header, waits that duration, and resends the request once. If the server does not provide a `Retry-After` header, the delay defaults to zero.

**`ThrottleRetryHandler`** is the recommended choice for production use. It handles multiple transient error codes, supports configurable retry counts, computes delays with backoff/jitter when no `Retry-After` header is present, and caps delays to prevent unbounded waits.

> **Recommendation:** Use `ThrottleRetryHandler` for new code. `ThrottleRecoveryHandler` remains available for backward compatibility or minimal retry-once scenarios.

## References

- [RFC 9110 Section 10.2.3 -- Retry-After](https://httpwg.org/specs/rfc9110.html#field.retry-after)
- [Exponential Backoff (Wikipedia)](https://en.wikipedia.org/wiki/Exponential_backoff)
- [Thundering Herd Problem](https://en.wikipedia.org/wiki/Thundering_herd_problem)
