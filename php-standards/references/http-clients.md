# HTTP Clients

This file owns universal PHP outbound HTTP client guidance for client selection and reuse, PSR-18, PSR-7, and PSR-17 usage, timeouts, TLS verification, redirects, SSRF protection, retries, and common mistakes. For package recommendations and evaluation, see `references/toolchain.md` and `references/packages.md`. For inbound HTTP security headers and secrets, see `references/security.md`. For background processing of slow outbound calls, see `references/performance.md`. For framework-specific HTTP client APIs, see the active framework file under `references/frameworks/`. This file does not cover server lifecycle or inbound server configuration.

## Client selection and reuse

- Use the framework HTTP client when the project uses a framework. Use a PSR-18 client in framework-agnostic code. For package recommendations, see `references/toolchain.md`.
- Depend on `Psr\Http\Client\ClientInterface` in framework-agnostic code. Use PSR-17 factories to create PSR-7 requests and streams.
- Configure one client per remote service or credential scope. Set the base URI, headers, timeouts, TLS settings, redirect policy, and retry policy on that client. Inject the client into the application service. Do not construct a new client for each call.
- Reuse the client within a request, worker, or batch. Do not assume that connections persist across PHP-FPM requests. In long-running workers, reuse the client and handle reconnects.
- Do not use `file_get_contents()` on HTTP URLs or raw cURL for application HTTP requests when a configured client is available.

## PSR-18, PSR-7, and PSR-17 usage

Inject `Psr\Http\Client\ClientInterface` and the PSR-17 factories that create the request messages. Do not couple application code to a concrete PSR-7 message class:

```php
<?php

declare(strict_types=1);

use Psr\Http\Client\ClientInterface;
use Psr\Http\Message\RequestFactoryInterface;
use Psr\Http\Message\StreamFactoryInterface;

final class BillingClient
{
    public function __construct(
        private readonly ClientInterface $http,
        private readonly RequestFactoryInterface $requests,
        private readonly StreamFactoryInterface $streams,
    ) {}

    public function sendInvoice(string $payload): string
    {
        $request = $this->requests
            ->createRequest('POST', 'https://billing.example.com/invoices')
            ->withHeader('Content-Type', 'application/json')
            ->withBody($this->streams->createStream($payload));

        $response = $this->http->sendRequest($request);

        if ($response->getStatusCode() < 200 || $response->getStatusCode() >= 300) {
            throw new \RuntimeException('Billing request failed with status ' . $response->getStatusCode());
        }

        return (string) $response->getBody();
    }
}
```

- PSR-18 returns 4xx and 5xx responses as normal responses. Check status codes explicitly.
- PSR-18 throws `ClientExceptionInterface` when the client cannot send the request or parse the response. A network failure, including a timeout, throws `NetworkExceptionInterface`.
- PSR-18 does not define timeout, TLS, redirect, or retry options. Configure these options on the concrete client or client factory.
- PSR-18 does not define redirect behavior. Check the concrete client behavior and handle 3xx responses explicitly.

## Timeouts

- Set an explicit connection timeout and total request timeout for every service. Do not use zero or unlimited timeouts in production.
- Set the connection timeout lower than the total timeout. Set the total timeout to bound the complete request and response body.
- When a client separates idle or read timeouts from the total timeout, set both.
- Include retry attempts and retry delays in the overall request deadline.

In Guzzle 8, `timeout` defaults to `0`, which disables the total timeout, and `connect_timeout` defaults to `60` seconds. Set both explicitly:

```php
<?php

declare(strict_types=1);

use GuzzleHttp\Client;

$http = new Client([
    'timeout' => 5.0,
    'connect_timeout' => 2.0,
    'verify' => true,
    'allow_redirects' => false,
]);
```

`GuzzleHttp\Client` implements `Psr\Http\Client\ClientInterface`. Guzzle `sendRequest()` disables redirects and HTTP error exceptions. When you call Guzzle methods directly, configure redirect and error behavior explicitly.

## TLS verification

- Keep certificate and hostname verification enabled for every HTTPS request.
- Never disable peer or hostname verification in application code, including as a temporary workaround. Use a trusted CA bundle or certificate path for private CAs.
- Use HTTPS for external APIs. Do not send API keys, cookies, or other credentials over plain HTTP unless the endpoint is local and the project documents the exception.
- Do not use test-only verification bypasses in production code.

## Redirects

- Do not automatically follow redirects for user-controlled URLs or for requests that carry credentials. Disable redirect following or set an explicit maximum, such as three redirects.
- Allow only `http` and `https` schemes for redirected targets.
- Revalidate every redirect target against the SSRF protection rules below before following it.
- Do not forward `Authorization`, `Cookie`, API keys, or other credentials to a different origin. Configure or verify this behavior instead of relying on client defaults.
- Keep the redirect hop limit and the request timeout as bounds on redirect chains.

## SSRF protection

- Treat every user-supplied URL as untrusted. Prefer an allowlist of scheme, hostname, port, and path.
- Reject URL credentials and schemes other than `http` and `https`.
- Compare normalized hostnames with exact matches. Do not use substring or suffix matching.
- Resolve all A and AAAA records and validate every resolved IP address against the permitted networks.
- Block loopback, private, shared address space, link-local, metadata, multicast, reserved, unspecified, and IPv4-mapped IPv6 addresses.
- Connect to a validated IP address while preserving the original hostname for the Host header, TLS SNI, and certificate verification. This prevents DNS rebinding between validation and connection.
- Revalidate redirects, retries, and fallback connections against the same policy. Do not retry a blocked destination.
- When the application uses an HTTP proxy, require the proxy to enforce the same destination policy because the application cannot validate the proxy's destination.
- Do not rely on `filter_var($ip, FILTER_VALIDATE_IP, FILTER_FLAG_NO_PRIV_RANGE | FILTER_FLAG_NO_RES_RANGE)` alone. That check accepts special-purpose addresses such as `100.64.0.1` and `224.0.0.1`. Use an explicit allowlist and a complete IP range check.

## Retries

- Retry only idempotent methods, such as `GET`, `HEAD`, `PUT`, `DELETE`, `OPTIONS`, and `TRACE`, or requests with a server-supported idempotency key.
- Retry only transient transport failures and retryable response statuses such as `408`, `429`, `502`, `503`, and `504`. Do not retry validation errors, authentication errors, or other non-transient client errors.
- Use a bounded number of attempts with exponential backoff and jitter. Cap the delay and the total elapsed time.
- Respect a valid `Retry-After` header when the service sends one.
- Make request bodies replayable before retrying. Recreate the request or use a rewindable body. Do not reuse a consumed one-shot stream.
- Avoid nested retries across the HTTP client, queue worker, and caller. Assign retry ownership to one layer.
- PSR-18 does not define retries. Use framework retry configuration or client middleware. Guzzle provides `Middleware::retry()`; pass a decider that enforces the retry policy.

## Framework integration

Follow the active framework file for framework-specific HTTP client APIs and conventions:

- `references/frameworks/laravel.md`
- `references/frameworks/symfony.md`
- `references/frameworks/codeigniter.md`

## Common HTTP client mistakes

| Mistake                                                       | Fix                                                                                                                        |
| ------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| Creating a new client for each request                        | Configure one client per remote service and inject it; reuse it within a request, worker, or batch.                        |
| Leaving timeouts unset or set to `0`                          | Set explicit connection and total timeouts for every service; include retries in the overall deadline.                     |
| Disabling TLS certificate or hostname verification            | Keep peer and hostname verification enabled; configure a trusted CA bundle for private CAs.                                |
| Following redirects without target validation                 | Disable redirects for user-controlled URLs and credential-bearing requests, or revalidate each target and limit redirects. |
| Passing user-controlled URLs directly to the client           | Enforce scheme and hostname allowlists, resolve and validate all addresses, and block special-purpose ranges.              |
| Relying on `filter_var()` private and reserved flags alone    | Use an explicit allowlist and complete IP range checks, including IPv4-mapped IPv6 and shared or multicast ranges.         |
| Retrying non-idempotent requests or all 4xx and 5xx responses | Retry only idempotent requests or idempotency-keyed requests on transient failures with bounded backoff.                   |
| Retrying a consumed or non-rewindable request body            | Build a replayable body or recreate the request for each attempt.                                                          |
| Forwarding credentials across redirect origins                | Disable redirects or ensure credentials are removed for cross-origin targets; do not rely on client defaults.              |
