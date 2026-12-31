# Toolchain

## PHP version management

Use a `.php-version` file at the project root to pin the PHP version:

```text
8.3
```

For local version switching, use [phpenv](https://github.com/phpenv/phpenv) or [mise](https://mise.jdx.dev/) (`mise use php@8.3`).

For CI workflow setup and PHP version matrices, see `references/ci.md`.

## Tool and package PHP compatibility

The `Composer PHP constraint` column records the `require.php` constraint declared by the listed package release line. `n/a (PHP extension)` marks a PHP extension without a Composer constraint. Select the newest release line compatible with the project's declared PHP version and any framework-specific constraint. Pin exact installed versions through `composer.lock`. Framework-specific packages and framework compatibility stay in the active framework file. Composer CLI version gates are in `references/packages.md`. Symfony component `7.4` and `6.4` rows are LTS lines. OpenTelemetry API, SDK, and exporter rows must be selected as a mutually compatible set: API `1.14.x`, SDK `1.21.x`, and exporter `1.8.x` for PHP 8.2+, or API `1.10.x`, SDK `1.15.x`, and exporter `1.4.x` for PHP 8.1.

Reviewed against Packagist and PECL package metadata on 2026-12-29.

| Purpose                       | Package or tool                      | Release line  | Composer PHP constraint | Notes                                                    |
| ----------------------------- | ------------------------------------ | ------------- | ----------------------- | -------------------------------------------------------- |
| Testing                       | `phpunit/phpunit`                    | 13.x          | `>=8.4.1`               | -                                                        |
| Testing                       | `phpunit/phpunit`                    | 12.x          | `>=8.3`                 | `PHPUnit 12.5` behavior is referenced in this skill      |
| Testing                       | `phpunit/phpunit`                    | 11.x          | `>=8.2`                 | -                                                        |
| Testing                       | `phpunit/phpunit`                    | 10.x          | `>=8.1`                 | -                                                        |
| Expressive test runner        | `pestphp/pest`                       | 5.x           | `^8.4`                  | -                                                        |
| Expressive test runner        | `pestphp/pest`                       | 4.x           | `^8.3.0`                | -                                                        |
| Expressive test runner        | `pestphp/pest`                       | 3.x           | `^8.2.0`                | -                                                        |
| Expressive test runner        | `pestphp/pest`                       | 2.35.x        | `^8.1.0`                | 2.36+ requires `^8.2.0`                                  |
| Mocking                       | `mockery/mockery`                    | 1.6.x         | `>=7.3`                 | -                                                        |
| Static analysis               | `phpstan/phpstan`                    | 2.x           | `^7.4\|^8.0`            | -                                                        |
| Static analysis               | `phpstan/phpstan-deprecation-rules`  | 2.x           | `^7.4 \|\| ^8.0`        | Use with PHPStan 2.x                                     |
| Code style fixer              | `friendsofphp/php-cs-fixer`          | 3.x           | `^7.4 \|\| ^8.0`        | -                                                        |
| Refactoring                   | `rector/rector`                      | 2.x           | `^7.4\|^8.0`            | -                                                        |
| Compatibility analysis        | `phpcompatibility/php-compatibility` | 9.3.5         | `>=5.3`                 | Optional; stable line predates PHP 8                     |
| Compatibility analysis        | `phpcompatibility/php-compatibility` | 10.0.0-alpha3 | `>=7.2`                 | Optional prerelease; requires PHP_CodeSniffer `^4.0.2`   |
| Coverage collection           | `pcov` (extension)                   | 1.0.x         | `n/a (PHP extension)`   | PECL 1.0.12 lists PHP 7.1.0 or newer                     |
| Coverage collection           | Xdebug (extension)                   | 3.x           | `n/a (PHP extension)`   | PECL 3.5.3 lists PHP 8.0.0 through 8.5.x; verify PHP 8.6 |
| Logging (PSR-3)               | `monolog/monolog`                    | 3.x           | `>=8.1`                 | -                                                        |
| Metrics and tracing           | `open-telemetry/api`                 | 1.14.x        | `^8.2`                  | -                                                        |
| Metrics and tracing           | `open-telemetry/api`                 | 1.10.x        | `^8.1`                  | -                                                        |
| Metrics and tracing           | `open-telemetry/sdk`                 | 1.21.x        | `^8.2`                  | -                                                        |
| Metrics and tracing           | `open-telemetry/sdk`                 | 1.15.x        | `^8.1`                  | -                                                        |
| Metrics and tracing           | `open-telemetry/exporter-otlp`       | 1.8.x         | `^8.2`                  | -                                                        |
| Metrics and tracing           | `open-telemetry/exporter-otlp`       | 1.4.x         | `^8.1`                  | -                                                        |
| HTTP client (PSR-18)          | `guzzlehttp/guzzle`                  | 8.x           | `^7.4 \|\| ^8.0`        | -                                                        |
| HTTP client (PSR-18)          | `symfony/http-client`                | 8.2           | `>=8.4.1`               | -                                                        |
| HTTP client (PSR-18)          | `symfony/http-client`                | 7.4           | `>=8.2`                 | -                                                        |
| HTTP client (PSR-18)          | `symfony/http-client`                | 6.4           | `>=8.1`                 | -                                                        |
| Dependency injection (PSR-11) | `php-di/php-di`                      | 7.x           | `>=8.0`                 | -                                                        |
| Dependency injection (PSR-11) | `league/container`                   | 5.x           | `^8.1`                  | -                                                        |
| Validation                    | `respect/validation`                 | 3.x           | `>=8.5`                 | -                                                        |
| Validation                    | `respect/validation`                 | 2.x           | `>=8.1`                 | Use when the 3.x PHP 8.5 floor is too high               |
| Validation                    | `symfony/validator`                  | 8.2           | `>=8.4.1`               | -                                                        |
| Validation                    | `symfony/validator`                  | 7.4           | `>=8.2`                 | -                                                        |
| Validation                    | `symfony/validator`                  | 6.4           | `>=8.1`                 | -                                                        |
| JSON serialization            | `symfony/serializer`                 | 8.2           | `>=8.4.1`               | -                                                        |
| JSON serialization            | `symfony/serializer`                 | 7.4           | `>=8.2`                 | -                                                        |
| JSON serialization            | `symfony/serializer`                 | 6.4           | `>=8.1`                 | -                                                        |
| JSON serialization            | `crell/serde`                        | 1.6.x         | `~8.2`                  | -                                                        |
| JSON serialization            | `crell/serde`                        | 1.4.x         | `~8.1`                  | 1.5+ requires `~8.2`                                     |
| CLI applications              | `symfony/console`                    | 8.2           | `>=8.4.1`               | -                                                        |
| CLI applications              | `symfony/console`                    | 7.4           | `>=8.2`                 | -                                                        |
| CLI applications              | `symfony/console`                    | 6.4           | `>=8.1`                 | -                                                        |

For package evaluation and dependency hygiene, see `references/packages.md`.

## Coverage drivers

Coverage requires the Xdebug or PCOV PHP extension loaded in the PHP CLI. These are PHP extensions, not Composer packages. Install the selected driver through the OS package manager, PIE, or the CI environment. For coverage targets and commands, see `references/testing.md`; for CI coverage setup, see `references/ci.md`.

- PCOV is faster than Xdebug for coverage and collects line coverage only. PCOV does not need `XDEBUG_MODE=coverage`.
- Xdebug also collects branch and path coverage. `XDEBUG_MODE=coverage` is only needed for Xdebug.
- Load only one coverage driver at a time.

## Composer

```bash
composer install          # install from lock file (CI, production)
composer update           # update within version constraints (development)
composer require foo/bar  # add a production dependency
composer require --dev foo/bar  # add a dev-only dependency
composer audit            # check for known CVEs
composer validate         # validate composer.json
composer outdated         # list packages with newer versions available
```

For `composer.lock` and `vendor/` layout rules, see `references/project-structure.md`.

## Code formatting: php-cs-fixer

Use [PHP CS Fixer](https://cs.symfony.com/) to enforce the project formatting standard defined in `references/style.md`. When `references/style.md` selects the PSR-12/PER indentation default, start with this default configuration:

```bash
composer require --dev friendsofphp/php-cs-fixer
```

Minimal `.php-cs-fixer.php`:

```php
<?php

$finder = PhpCsFixer\Finder::create()
    ->in([__DIR__ . '/src', __DIR__ . '/tests']);

return (new PhpCsFixer\Config())
    ->setRules([
        '@PER-CS'              => true,   // PER Coding Style (superset of PSR-12)
        '@PHP8x3Migration'     => true,   // PHP 8.3 safe migrations
        'strict_comparison'    => true,
        'declare_strict_types' => true,
    ])
    ->setFinder($finder)
    ->setRiskyAllowed(true);
```

Follow `references/style.md` for formatter precedence and indentation conflicts.

Run the check:

```bash
vendor/bin/php-cs-fixer fix --dry-run --diff
```

For framework-specific formatter and analyzer recommendations, see the active framework file.

## Static analysis: PHPStan

[PHPStan](https://phpstan.org/) is the industry-standard static analyzer. Aim for `level: max` in greenfield projects (level 5 is a pragmatic starting point for legacy code):

```bash
composer require --dev phpstan/phpstan phpstan/phpstan-deprecation-rules
```

Set `phpVersion` to the declared project version (for example `80300`). Use `80100` or `80200` for projects that override the 8.3 floor.

`phpstan.neon`:

```neon
includes:
    - vendor/phpstan/phpstan-deprecation-rules/rules.neon
parameters:
    level: max
    phpVersion: 80300
    paths:
        - src
        - tests
```

Run the check:

```bash
vendor/bin/phpstan analyse --error-format=github
```

Alternative: [Psalm](https://psalm.dev/) (similar capability, different annotation syntax). Teams should pick one and be consistent.

## Deprecated, removed, and no-op API detection

- **PHPStan with `phpstan/phpstan-deprecation-rules`**: primary static detector. It reports built-in and userland `@deprecated` symbols at every level, including level 0. It is gated by `phpVersion`. It does not detect every removed or no-op API, or runtime-only patterns such as `preg_replace()` modifiers.
- **Runtime and test diagnostics**: runtime and PHPUnit settings can fail on deprecations. See `references/error-handling.md` for `E_ALL` and `error_reporting`, `references/testing.md` for PHPUnit deprecation-failure behavior and configuration, and `references/ci.md` for the CI command gate. The compatibility table above lists supported PHPUnit and runner versions.
- **Rector**: `vendor/bin/rector process --dry-run` removes some deprecated and no-op calls, but it is not a complete detector. Rector 2.9.7 removed `utf8_encode()` and `setAccessible()` with `withPhpSets(php83: true)` and did not rewrite `strftime()`. Treat Rector as a refactoring aid, not the detection gate.
- **PHPCompatibility**: optional. The compatibility table lists the stable and prerelease lines and their requirements. Do not add it to the default toolchain. Pin and verify it against the project's PHP version range if used.
- **IDE inspections**: optional. Set the IDE PHP language level to the declared version. IDE deprecation inspections are not a CI gate.

## CI and pre-commit

For CI/CD workflows, PHP version matrices, Composer validation and audit in CI, pre-commit hooks, release workflows, and dependency updates, see `references/ci.md`.

## Rector (automated refactoring)

[Rector](https://getrector.com/) automates PHP version upgrades and code modernization:

```bash
composer require --dev rector/rector
```

```php
<?php

// rector.php
use Rector\Config\RectorConfig;

return RectorConfig::configure()
    ->withPaths([__DIR__ . '/src', __DIR__ . '/tests'])
    ->withPhpSets()
    ->withPreparedSets(deadCode: true, codeQuality: true);
```

Run `rector process --dry-run` to preview changes before applying.
