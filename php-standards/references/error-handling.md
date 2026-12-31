# Error Handling

## Exception hierarchy

PHP has two parallel hierarchies. Use the right base class:

| Base class                  | When to use                                              |
| --------------------------- | -------------------------------------------------------- |
| `\LogicException`           | Programming errors detectable at compile/startup time    |
| `\RuntimeException`         | Conditions outside the normal flow at runtime            |
| `\InvalidArgumentException` | Wrong argument type or value (extends LogicException)    |
| `\OutOfRangeException`      | Index/key out of expected range (extends LogicException) |
| `\DomainException`          | Domain constraint violation (extends LogicException)     |

Always extend a specific SPL exception rather than `\Exception` directly.

## Throw exceptions, not error codes

```php
// BAD: caller must remember to check return value
public function findUser(int $id): ?User
{
    return null; // signals "not found"; easy to ignore
}

// GOOD: exception is impossible to ignore
public function findUser(int $id): User
{
    $user = $this->repository->find($id);
    if ($user === null) {
        throw new UserNotFoundException("User $id not found");
    }
    return $user;
}
```

When the absence of a value is a normal, expected outcome (e.g. search), return `null` or an empty collection. Reserve exceptions for truly exceptional conditions.

## Do not swallow exceptions

Never catch an exception with an empty body. Handle the exception, log it at the boundary, or rethrow it:

```php
// BAD: failure is hidden
try {
    $this->process($data);
} catch (\Throwable $e) {
}

// GOOD: preserve the cause
try {
    $this->process($data);
} catch (\Throwable $e) {
    throw new ProcessingException('Processing failed', previous: $e);
}
```

## Discarding return values (`#[\NoDiscard]` and `(void)`)

Use `#[\NoDiscard]` on a function or method whose return value must be consumed. The attribute is ignored on PHP 8.4 and earlier; PHP 8.5 and later emits a warning when the return value is unused. Place the attribute on the concrete implementation: an interface or abstract declaration does not trigger the warning, and an overriding method must repeat the attribute. A method imported from a trait keeps the attribute because the trait method is copied into the using class.

On PHP 8.5 and later, use `(void)` only as a statement to intentionally discard a value. Do not use `(void)` on a project that also supports PHP 8.3 or 8.4 because it is a parse error before PHP 8.5. On those versions, assign the result to a temporary variable such as `$_` when a discard must be documented, or fix the caller to consume the value.

PHP 8.5 and later:

```php
<?php

declare(strict_types=1);

#[\NoDiscard]
function saveOrder(): int
{
    return 1;
}

$result = saveOrder(); // consumed
(void) saveOrder();     // intentionally discarded on PHP 8.5+; use $_ = saveOrder() on PHP 8.3/8.4
```

## Custom exception classes

Define custom exceptions per domain boundary. This lets callers distinguish and handle them precisely:

```php
// Domain exception: in the domain layer
final class InsufficientFundsException extends \DomainException
{
    public function __construct(
        public readonly float $requested,
        public readonly float $available,
        ?\Throwable $previous = null,
    ) {
        parent::__construct(
            "Insufficient funds: requested $requested, available $available",
            0,
            $previous,
        );
    }
}
```

Catch by the most specific type available:

```php
try {
    $account->debit($amount);
} catch (InsufficientFundsException $e) {
    return $this->respondWith422("Balance too low: available {$e->available}");
} catch (\DomainException $e) {
    return $this->respondWith422($e->getMessage());
}
```

## Chaining exceptions

Always pass the original exception as `$previous` when re-throwing or wrapping, so the full stack trace is preserved:

```php
// BAD: original cause is lost
try {
    $pdo->exec($sql);
} catch (\PDOException $e) {
    throw new DatabaseException('Query failed');
}

// GOOD: original exception is preserved
try {
    $pdo->exec($sql);
} catch (\PDOException $e) {
    throw new DatabaseException('Query failed', previous: $e);
}
```

## Do not log and rethrow

Either log or rethrow, not both. The entry point (controller, command, job) should handle logging; lower layers should propagate:

```php
// BAD: double-logged by the time it reaches the top
try {
    $this->service->process($data);
} catch (\RuntimeException $e) {
    $this->logger->error($e->getMessage()); // logged here …
    throw $e;                               // … and again above
}

// GOOD: propagate; let the top-level handler log
$this->service->process($data);
```

For structured logging, levels, context, and correlation IDs, see `references/observability.md`. For CLI exit codes, standard streams, and top-level cleanup, see `references/cli-applications.md`.

## Error levels and error_reporting

In production, configure PHP to log all errors but display none:

```ini
error_reporting = E_ALL
display_errors  = Off
log_errors      = On
```

In development:

```ini
error_reporting = E_ALL
display_errors  = On
```

Never use `@` to suppress errors. Diagnose and fix root causes. Treat `E_DEPRECATED` as a failure in development rather than suppressing it; see `references/testing.md` for PHPUnit test configuration and `references/ci.md` for the CI gate.

## Converting PHP errors to exceptions

Use a custom error handler to promote PHP warnings/notices to exceptions during development and testing:

```php
set_error_handler(static function (int $severity, string $message, string $file, int $line): bool {
    if (!(error_reporting() & $severity)) {
        return false;
    }
    throw new \ErrorException($message, 0, $severity, $file, $line);
});
```

## finally

`finally` blocks execute regardless of whether an exception was thrown or caught. Use for cleanup (closing connections, releasing locks):

```php
$handle = fopen($path, 'r');
try {
    process($handle);
} finally {
    fclose($handle); // always runs
}
```

## Typed exceptions in catch (PHP 8.0+)

Catch multiple exception types in one block when handling them identically:

```php
try {
    fetchRemoteData();
} catch (NetworkException|TimeoutException $e) {
    retry($e);
}
```

## Result objects (alternative to exceptions for expected failure)

For recoverable failures in performance-sensitive code (e.g. parsing), consider a Result type instead of throwing:

```php
final class Result
{
    private function __construct(
        public readonly bool $ok,
        public readonly mixed $value,
        public readonly ?string $error = null,
    ) {}

    public static function success(mixed $value): self
    {
        return new self(true, $value);
    }

    public static function failure(string $error): self
    {
        return new self(false, null, $error);
    }
}
```

Use Result sparingly, only when exceptions would create unacceptable overhead in a tight loop.
