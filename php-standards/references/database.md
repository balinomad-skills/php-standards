# Database Access

This file owns universal PHP database access guidance for connection handling, PDO setup, transaction scope and rollback, NULL handling, migration deployment rules, and common database mistakes. For SQL injection prevention, see `references/security.md`. For query optimization and N+1 prevention, see `references/performance.md`. For database test transactions and rollback, see `references/testing.md`. For DSN, environment, validation, and redaction, see `references/configuration.md`. For PDO selection and extension requirements, see `references/packages.md`. For framework-specific database and migration conventions, see the active framework file under `references/frameworks/`.

## Connection handling

Create one PDO connection per request or bootstrap and inject it through repositories or a database service. Do not open a connection per query or function.

```php
<?php

declare(strict_types=1);

$pdo = new PDO(
    $dsn,
    $user,
    $password,
    [
        PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
        PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
    ],
);
```

- Set `PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION` and `PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC` explicitly.
- Set `PDO::ATTR_EMULATE_PREPARES => false` only for drivers that support native prepared statements when the project requires native prepares. Verify driver behavior before using it.
- Reuse the connection in long-running workers and handle reconnect after connection loss.
- Do not enable persistent connections by default. Require measured need and stale-state handling before enabling them.
- Configure DSN and connection settings through `references/configuration.md`. Keep credentials and secret handling in `references/security.md`. Require `ext-pdo` and the driver extension through `references/packages.md`.
- On PHP 8.4 and later, driver-specific PDO subclasses are available: `Pdo\Mysql`, `Pdo\Pgsql`, `Pdo\Sqlite`, `Pdo\Odbc`, `Pdo\Firebird`, and `Pdo\DbLib`. Use the matching subclass for driver-specific attributes and methods when the driver extension is loaded. On PHP 8.5 and later, use `Pdo\<Driver>::ATTR_*` constants and methods instead of deprecated `PDO::MYSQL_*`, `PDO::PGSQL_*`, `PDO::SQLITE_*`, `PDO::pgsql*()`, and `PDO::sqlite*()`. On PHP 8.3 and earlier, use `PDO` and the `PDO::*` constants.

PHP 8.4 and later:

```php
<?php

declare(strict_types=1);

$pdo = new Pdo\Sqlite('sqlite::memory:', null, null, [
    PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
    Pdo\Sqlite::ATTR_OPEN_FLAGS => Pdo\Sqlite::OPEN_READWRITE | Pdo\Sqlite::OPEN_CREATE,
]);
```

## Database layer selection

- Use the active framework's database layer when a project uses a framework; see the active framework file for framework-specific database APIs.
- Use PDO with prepared statements for framework-agnostic code.
- Use a database abstraction layer only when the project already uses one. Do not add an abstraction package solely for simple queries; see `references/packages.md`.
- Do not mix raw PDO and an ORM in the same unit of work unless they share the same connection and transaction.

## Transactions

Wrap multi-statement writes in an explicit transaction. Catch `Throwable`, roll back only when `inTransaction()` is true, and rethrow the exception.

```php
<?php

declare(strict_types=1);

function runTransaction(PDO $pdo): void
{
    try {
        $pdo->beginTransaction();

        // Perform related writes with the same connection.

        $pdo->commit();
    } catch (Throwable $exception) {
        if ($pdo->inTransaction()) {
            $pdo->rollBack();
        }

        throw $exception;
    }
}
```

- Do not swallow transaction failures or continue after a failed write.
- Keep transaction scope in the service or application layer.
- PDO does not support nested transactions. Use savepoints or the framework transaction manager when nesting is required.
- Avoid DDL inside transactions on databases with implicit commits, including MySQL and Oracle. Keep DDL migrations separate from data transactions.

## NULL handling

- Treat SQL NULL as PHP `null` and use nullable PHP types.
- Check with `=== null`. Do not use `empty()` or truthiness checks because `0`, `false`, and `''` are valid values.
- Use `IS NULL` and `IS NOT NULL` in SQL, not `= NULL`.
- Use `bindValue()` with `PDO::PARAM_NULL` when binding nullable values and when parameter types matter. `PDOStatement::execute()` with an array treats all values as `PDO::PARAM_STR`.
- Map database values to typed domain objects explicitly. Do not rely on driver-specific implicit string or integer conversion.

```php
<?php

declare(strict_types=1);

function loadEmail(PDO $pdo, int $id): ?string
{
    $statement = $pdo->prepare('SELECT email FROM users WHERE deleted_at IS NULL AND id = :id');
    $statement->bindValue(':id', $id, PDO::PARAM_INT);
    $statement->execute();
    $row = $statement->fetch();

    if ($row === false) {
        return null;
    }

    return $row['email'] === null ? null : (string) $row['email'];
}
```

## Queries and N+1 prevention

For query optimization, indexes, eager loading, pagination, and N+1 prevention, see `references/performance.md`.

## SQL injection

For parameterized queries and SQL injection prevention, see `references/security.md`. Use prepared statements and bound values for SQL values; transaction and NULL binding guidance here does not replace the parameterization rules in `references/security.md`.

## Migrations

- Use the active framework migration tool and commit migrations with application code.
- Run migrations as a separate single-instance deployment step.
- Do not run migrations automatically during every application startup in multi-replica deployments.
- Keep DDL migrations separate from data transactions on databases with implicit DDL commits.
- Test migrations against a representative database before production.
- For framework-specific migration commands and workflows, see `references/frameworks/laravel.md`, `references/frameworks/symfony.md`, and `references/frameworks/codeigniter.md`.

## Framework integration

Follow the active framework file for framework-specific database APIs, transaction helpers, and migration workflows:

- `references/frameworks/laravel.md`
- `references/frameworks/symfony.md`
- `references/frameworks/codeigniter.md`

## Common database mistakes

| Mistake                                                             | Fix                                                                                                      |
| ------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| Opening a new connection per query or function                      | Create one connection per request or bootstrap and inject it through repositories or a database service. |
| Silent error handling or swallowed `PDOException`                   | Set `PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION` and let failures propagate after rollback.             |
| Using the default `FETCH_BOTH` and duplicate numeric and named keys | Set `PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC`.                                                  |
| Passing typed or nullable values through `execute()` arrays         | Use `bindValue()` with the appropriate `PDO::PARAM_*` type, including `PDO::PARAM_NULL`.                 |
| Comparing with `= NULL`                                             | Use `IS NULL` or `IS NOT NULL`.                                                                          |
| Using `empty()` or truthiness checks for null checks                | Check with `=== null`; `0`, `false`, and `''` are valid values.                                          |
| Missing rollback on exceptions                                      | Catch `Throwable`, roll back when `inTransaction()` is true, and rethrow.                                |
| Running migrations on every application startup                     | Run migrations as a separate single-instance deployment step.                                            |
| Issuing queries in loops and causing N+1 patterns                   | Use eager loading, batched queries, or joins; see `references/performance.md`.                           |
| Concatenating SQL instead of using parameters                       | Use prepared statements and bound values; see `references/security.md`.                                  |
