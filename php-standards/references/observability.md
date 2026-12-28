# Observability

This file owns universal PHP observability guidance for structured logging, metrics, and tracing. For log-and-rethrow and PHP error reporting, see `references/error-handling.md`. For secret, PII, and logging prohibitions, see `references/security.md`. For config-object redaction, see `references/configuration.md`. For profiling tools and bottleneck analysis, see `references/performance.md`. For CLI standard stream separation and command entrypoints, see `references/cli-applications.md`. For logger test assertions, see `references/testing.md`. For package recommendations, see `references/toolchain.md` and `references/packages.md`. For framework-specific logging APIs and observability integration, see the active framework file under `references/frameworks/`.

## Structured logging

- Inject `Psr\Log\LoggerInterface` through constructor or method injection. Do not instantiate loggers in domain services.
- Pass a literal message and put variable values in the context array. Example: `$logger->info('Order {orderId} paid.', ['orderId' => $orderId])`. Do not concatenate values into the message.
- Use RFC 5424 levels: `debug` for diagnostics disabled in production, `info` for significant normal events, `notice` for normal but noteworthy events, `warning` for recoverable anomalies, `error` for failed operations, and `critical`, `alert`, or `emergency` for severe service impact.
- Pass throwables as the `exception` context key. Example: `$logger->error('Payment provider failed.', ['exception' => $exception])`. Do not stringify exceptions into the message.
- Keep context values scalar, array, `DateTimeInterface`, enum, stringable, or throwable values that the configured formatter can encode. Do not pass request objects, entities, resources, closures, or unbounded payloads.
- Attach a request or job correlation ID at the HTTP, console, or queue entry point. In long-running workers, reset request-scoped log context between jobs and requests.
- Log at the boundary and do not log and rethrow. See `references/error-handling.md`.
- Apply the secret and PII rules in `references/security.md` to context values, exception messages, and stack traces. Redact config objects as described in `references/configuration.md`.
- Configure log levels and output once at startup. Use JSON lines in production and human-readable text in local development. Write to the platform's configured output stream, such as `php://stderr` for container logs.
- PSR-3 defines the logger contract, not a JSON format. Configure a formatter such as `Monolog\Formatter\JsonFormatter` for structured output. Add `Monolog\Processor\PsrLogMessageProcessor` only when a human-readable formatter must interpolate `{placeholders}` into the message.

```php
<?php

declare(strict_types=1);

use Psr\Log\LoggerInterface;

final class OrderService
{
    public function __construct(
        private readonly LoggerInterface $logger,
    ) {}

    public function markPaid(string $orderId): void
    {
        $this->logger->info('Order {orderId} marked paid.', [
            'orderId' => $orderId,
        ]);
    }
}
```

```php
<?php

declare(strict_types=1);

use Monolog\Formatter\JsonFormatter;
use Monolog\Handler\StreamHandler;
use Monolog\Level;
use Monolog\Logger;

$handler = new StreamHandler('php://stderr', Level::Info);
$handler->setFormatter(new JsonFormatter());

$logger = new Logger('app', [$handler]);
$logger->info('Order {orderId} marked paid.', ['orderId' => 'ord_123']);
```

## Metrics

- Use metrics for aggregate counts, rates, latencies, sizes, and current resource levels. Do not use metrics as an event log.
- Use counters for monotonic totals, gauges for current values, and histograms for latency and size distributions.
- Include units in metric names and use stable names. Example: use `http.server.request.duration` with unit `s`, and `orders.processed` for a count.
- Keep attributes low-cardinality. Never use user IDs, email addresses, UUIDs, raw URLs with query strings, or unbounded exception messages as labels.
- Never include secrets or PII in metric attributes. See `references/security.md`.
- Current OpenTelemetry PHP packages require PHP 8.2 or newer. Verify a compatible package set before using them in PHP 8.1 and 8.2 override projects.
- Export metrics through OpenTelemetry OTLP to an OpenTelemetry Collector, then configure the collector for the monitoring backend. Keep metrics endpoints internal or authenticated.

```php
<?php

declare(strict_types=1);

use OpenTelemetry\API\Globals;

$meter = Globals::meterProvider()->getMeter('orders');

$processed = $meter->createCounter('orders.processed', '1', 'Orders processed.');
$processed->add(1, ['status' => 'paid']);

$duration = $meter->createHistogram('http.server.request.duration', 's', 'HTTP request duration.');
$duration->record(0.25, [
    'http.request.method' => 'GET',
    'http.response.status_code' => 200,
]);
```

## Tracing

- Create spans at HTTP request, queue job, and CLI command boundaries, and around slow external calls. Do not create spans for trivial functions.
- Follow OpenTelemetry semantic conventions where available. Use low-cardinality attributes and never include secrets or PII.
- Propagate W3C Trace Context through incoming and outgoing HTTP headers and job payloads.
- Record exceptions with `recordException()` and set error status before rethrowing. End every span and detach its active scope in a `finally` block.
- PHP-FPM request context does not persist across requests. Long-running workers must reset span context between jobs and requests.
- Use logs, metrics, and traces to identify slow paths, then profile with the tools in `references/performance.md`. For secret and PII rules, see `references/security.md`.

```php
<?php

declare(strict_types=1);

use OpenTelemetry\API\Globals;
use OpenTelemetry\API\Trace\StatusCode;

$tracer = Globals::tracerProvider()->getTracer('orders');

$chargeCard = static function (int $amountCents): void {
    if ($amountCents <= 0) {
        throw new \InvalidArgumentException('Amount must be positive.');
    }
};

$span = $tracer->spanBuilder('payment.charge')->startSpan();
$scope = $span->activate();

try {
    $span->setAttribute('payment.amount_cents', 1999);
    $chargeCard(1999);
} catch (\Throwable $exception) {
    $span->recordException($exception);
    $span->setStatus(StatusCode::STATUS_ERROR, $exception->getMessage());
    throw $exception;
} finally {
    $scope->detach();
    $span->end();
}
```

## Profiling

Use logs, metrics, and traces to identify slow paths, then profile with the tools in `references/performance.md`.

## Common mistakes

| Mistake                                                          | Fix                                                                                                                 |
| ---------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| Concatenating values into log messages                           | Keep a literal message and pass values in the context array.                                                        |
| Stringifying exceptions with `$e->getMessage()`                  | Pass `['exception' => $e]` so the formatter records exception details and stack trace.                              |
| Logging secrets, PII, raw request bodies, or full config objects | Apply `references/security.md` and redact config objects as described in `references/configuration.md`.             |
| Using high-cardinality metric labels                             | Use bounded attributes such as method, route template, status code, or job name; never use user IDs or raw URLs.    |
| Leaving spans unended or active scopes attached                  | End spans and detach scopes in `finally`.                                                                           |
| Using static global log context without resetting it             | Reset request-scoped log context and span context between jobs and requests in long-running workers.                |
| Treating PSR-3 as a JSON format                                  | Configure a formatter such as Monolog `JsonFormatter`; PSR-3 defines the logger interface only.                     |
| Duplicating profiling or security rules                          | Keep profiling in `references/performance.md` and security rules in `references/security.md`; cross-reference them. |
| Logging and rethrowing                                           | Log at one boundary and propagate; see `references/error-handling.md`.                                              |
