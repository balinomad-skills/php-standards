# Configuration Management

This file owns universal PHP configuration management for PHP projects. For secret storage and secret logging prohibitions, see `references/security.md`. For structured logging, see `references/observability.md`. For project layout, see `references/project-structure.md`. For CLI option parsing and command entrypoints, see `references/cli-applications.md`. For framework-specific conventions, see the active framework file under `references/frameworks/`.

## Precedence

Resolve configuration in one documented order, highest priority first:

1. CLI flags
2. Environment variables
3. Config files
4. Defaults

Implement this precedence once in one place. Do not let individual settings choose their own resolution order. External environment variables override values from `.env`.

## Environment variables and `.env`

- Treat environment variables as the primary configuration channel for containerized or orchestrated services.
- Use `.env` files for local development only. Never commit `.env`; keep `.env.example` without real values.
- Use the framework environment loader. Do not parse `.env` files with `parse_ini_file()`; `.env` is not INI.
- Use one access path consistently. Do not mix `$_ENV`, `$_SERVER`, and `getenv()`.
- `$_ENV` is populated only when `variables_order` includes `E`. When no framework loader exists, read environment variables once in a bootstrap with `getenv()`.
- Do not rely on assigning to `$_ENV` to change process environment variables. Use the process or test environment instead.
- For secret storage and secret logging prohibitions, see `references/security.md`. For structured logging, see `references/observability.md`.

## Config files

- Use trusted PHP config files that return arrays or the framework config directory.
- Keep secrets in environment variables or a secrets manager, not in committed config files.
- Load configuration once at bootstrap. Do not read environment variables or config files from domain or application code.
- Only include trusted config files from the project. Do not load config files from user-controlled paths.
- If you parse INI files, account for `parse_ini_file()` reserved keys and untrusted-input warnings. Use `INI_SCANNER_RAW` for untrusted input. Do not treat `.env` as INI.

## Fail-fast validation

Load and validate all required settings once at startup. Build a typed immutable configuration object or equivalent validated structure. Validate required values, types, ranges, URLs, and enums with `filter_var()` or explicit checks. Use `FILTER_VALIDATE_URL` for URLs and explicit checks for enums or allowed values. Throw a clear error that names the invalid key without printing the secret value. Do not defer validation to the first request that needs the value.

```php
<?php

declare(strict_types=1);

function requiredEnv(string $key): string
{
    $value = getenv($key);
    if ($value === false || $value === '') {
        throw new RuntimeException(sprintf('%s is not set', $key));
    }

    return $value;
}

function envInt(string $key, int $min, int $max): int
{
    $value = filter_var(requiredEnv($key), FILTER_VALIDATE_INT, [
        'options' => ['min_range' => $min, 'max_range' => $max],
    ]);
    if ($value === false) {
        throw new RuntimeException(sprintf('%s must be an integer between %d and %d', $key, $min, $max));
    }

    return $value;
}

function envBool(string $key): bool
{
    $value = filter_var(requiredEnv($key), FILTER_VALIDATE_BOOLEAN, FILTER_NULL_ON_FAILURE);
    if ($value === null) {
        throw new RuntimeException(sprintf('%s must be a boolean', $key));
    }

    return $value;
}
```

## Secret redaction

- Never dump or log raw config objects, arrays, or DSNs.
- Do not expose secret values as public properties.
- Implement `__debugInfo()` and an explicit redacted array or JSON representation for config objects. `var_dump()` and `print_r()` use `__debugInfo()`.
- On PHP 8.2 and later, mark secret-bearing function parameters with `#[\SensitiveParameter]` so stack traces redact them. On PHP 8.1, use manual redaction and do not pass secrets in exception messages.
- For secret logging prohibitions, see `references/security.md`. For structured logging, see `references/observability.md`.

```php
<?php

declare(strict_types=1);

final class Config
{
    public function __construct(
        private readonly string $databaseUrl,
        private readonly string $apiKey,
    ) {}

    public function databaseUrl(): string
    {
        return $this->databaseUrl;
    }

    public function apiKey(): string
    {
        return $this->apiKey;
    }

    public function __debugInfo(): array
    {
        return [
            'databaseUrl' => $this->redactDsn($this->databaseUrl),
            'apiKey' => '[REDACTED]',
        ];
    }

    private function redactDsn(string $dsn): string
    {
        return preg_replace('/:\/\/[^:@]+:[^@]+@/', '://[REDACTED]@', $dsn) ?? '[REDACTED]';
    }
}
```

PHP 8.2 and later:

```php
<?php

declare(strict_types=1);

function connect(#[\SensitiveParameter] string $apiKey): never
{
    throw new RuntimeException('Connection failed');
}
```

## Libraries versus applications

- Libraries accept configuration through constructors or explicit options. Never read environment variables, globals, or config files inside a library.
- Applications load and validate configuration in one composition root or bootstrap, then inject validated values.
- Keep library configuration testable without mutating process-global state.

## Framework integration

Follow the active framework file for framework-specific configuration loading and caching:

- `references/frameworks/laravel.md`
- `references/frameworks/symfony.md`
- `references/frameworks/codeigniter.md`

## Common configuration mistakes

| Mistake                                                       | Fix                                                                                                         |
| ------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| Hardcoded secrets or environment values                       | Load values from the environment or a secrets manager and inject validated configuration.                   |
| Ad hoc precedence or configuration reads in several places    | Resolve configuration once in one documented order and one bootstrap or composition root.                   |
| Direct `$_ENV` or `getenv()` reads in domain/application code | Read environment variables at bootstrap and inject a validated configuration object.                        |
| Lazy validation on first use                                  | Validate all required settings at startup and fail before handling requests or running commands.            |
| Dumping config objects or logging secrets                     | Redact config objects with `__debugInfo()` and explicit serializers; never log secret values.               |
| Libraries reading environment variables or files              | Accept configuration through constructors or explicit options and keep the library testable.                |
| Parsing `.env` with `parse_ini_file()`                        | Use the framework environment loader or a maintained loader; keep INI parsing for INI files.                |
| Mixing environment accessors or assuming `$_ENV` is populated | Use one access path and account for `variables_order`; use the framework loader or `getenv()` at bootstrap. |
