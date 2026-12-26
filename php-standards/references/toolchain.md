# Toolchain

## PHP version management

Use a `.php-version` file at the project root to pin the PHP version:

```text
8.3
```

For local version switching, use [phpenv](https://github.com/phpenv/phpenv) or [mise](https://mise.jdx.dev/) (`mise use php@8.3`).

In CI, set the PHP version explicitly:

```yaml
# GitHub Actions
- uses: shivammathur/setup-php@2.41.0
  with:
    php-version: "8.3"
    coverage: pcov
```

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

Never commit the `vendor/` directory. Always commit `composer.lock`.

## Code formatting: php-cs-fixer

Use [PHP CS Fixer](https://cs.symfony.com/) to enforce PSR-12 / PER style:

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

Run in CI:

```bash
vendor/bin/php-cs-fixer fix --dry-run --diff
```

Alternative: [Laravel Pint](https://laravel.com/docs/pint) (wraps php-cs-fixer with Laravel-specific defaults; zero-config for Laravel projects).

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

For Laravel, add the extension:

```bash
composer require --dev larastan/larastan phpstan/phpstan-deprecation-rules
```

```neon
includes:
    - vendor/larastan/larastan/extension.neon
    - vendor/phpstan/phpstan-deprecation-rules/rules.neon
parameters:
    level: max
    phpVersion: 80300
    paths:
        - app
```

Run in CI:

```bash
vendor/bin/phpstan analyse --error-format=github
```

Alternative: [Psalm](https://psalm.dev/) (similar capability, different annotation syntax). Teams should pick one and be consistent.

## Deprecated, removed, and no-op API detection

- **PHPStan with `phpstan/phpstan-deprecation-rules`**: primary static detector. It reports built-in and userland `@deprecated` symbols at every level, including level 0. It is gated by `phpVersion`. It does not detect every removed or no-op API, or runtime-only patterns such as `preg_replace()` modifiers.
- **Runtime and test diagnostics**: enable `E_ALL` in development. Treat `E_DEPRECATED` as a failure in tests and CI. PHPUnit 12.5 supports `--fail-on-deprecation`. Verify the option for the PHPUnit version allowed by the project's declared PHP version. PHPUnit 12 requires PHP 8.3 or later, so PHP 8.1 and 8.2 override projects need a compatible runner.
- **Rector**: `vendor/bin/rector process --dry-run` removes some deprecated and no-op calls, but it is not a complete detector. Rector 2.9.7 removed `utf8_encode()` and `setAccessible()` with `withPhpSets(php83: true)` and did not rewrite `strftime()`. Treat Rector as a refactoring aid, not the detection gate.
- **PHPCompatibility**: optional. Stable 9.3.5 predates PHP 8. Version 10.0.0-alpha3 supports PHP 7.2 or later and PHP_CodeSniffer 4.0.2 or later, but it is a prerelease. Do not add it to the default toolchain. Pin and verify it against the project's PHP version range if used.
- **IDE inspections**: optional. Set the IDE PHP language level to the declared version. IDE deprecation inspections are not a CI gate.
- **Table maintenance**: update the curated table in `references/pitfalls.md` when a supported PHP version is added or a PHP release changes deprecation status.

## Linting and pre-commit hooks

Use [GrumPHP](https://github.com/phpro/grumphp) or [CaptainHook](https://github.com/captainhookphp/captainhook) to run checks before every commit:

```yaml
# grumphp.yml
grumphp:
  tasks:
    phpcsfixer: ~
    phpstan: ~
    phpunit: ~
```

Or add a simple `.git/hooks/pre-commit` script that runs `composer test`.

## CI pipeline

Recommended minimal pipeline (GitHub Actions):

```yaml
name: CI

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7.0.1
      - uses: shivammathur/setup-php@2.41.0
        with:
          php-version: "8.3"
          coverage: pcov
      - run: composer install --no-progress --prefer-dist
      - run: composer validate
      - run: composer audit
      - run: vendor/bin/php-cs-fixer fix --dry-run --diff
      - run: vendor/bin/phpstan analyse
      - run: vendor/bin/phpunit --coverage-clover clover.xml
```

## Recommended libraries

| Purpose                       | Package                                    |
| ----------------------------- | ------------------------------------------ |
| Testing                       | `phpunit/phpunit`                          |
| Expressive test runner        | `pestphp/pest`                             |
| Mocking                       | `mockery/mockery`                          |
| Static analysis               | `phpstan/phpstan`                          |
| Code style fixer              | `friendsofphp/php-cs-fixer`                |
| Coverage collection           | `pcov` (extension) or Xdebug               |
| Logging (PSR-3)               | `monolog/monolog`                          |
| HTTP client (PSR-18)          | `guzzlehttp/guzzle`, `symfony/http-client` |
| Dependency injection (PSR-11) | `php-di/php-di`, `league/container`        |
| Validation                    | `respect/validation`, `symfony/validator`  |
| JSON serialization            | `symfony/serializer`, `crell/serde`        |

Avoid dependencies that are no longer actively maintained. Run `composer outdated` periodically and address stale packages.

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
