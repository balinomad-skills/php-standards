# CodeIgniter Conventions

Targets **CodeIgniter 4**. CodeIgniter 4 has no LTS designation. Only the latest version is maintained. CodeIgniter 3 is legacy; if detected, flag it and recommend upgrading.

## Version policy

Baseline prompt default: **CodeIgniter 4.7.x**. New-project recommendation: **CodeIgniter 4.7.x**.

| CodeIgniter         | Status                              | Supported PHP                          | Support window         | Notes                                                                                                      |
| ------------------- | ----------------------------------- | -------------------------------------- | ---------------------- | ---------------------------------------------------------------------------------------------------------- |
| 4.7.x               | Baseline; new-project target        | 8.2+; PHP 8.6 unverified               | Latest maintained line | Latest verified release 4.7.7 (2026-12-06); PHP 8.5 requires 4.7.0+.                                       |
| 4.6.x and older 4.x | Override only; unmaintained warning | Depends on version; PHP 8.6 unverified | Not maintained         | PHP 8.4 requires 4.6.0+; PHP 8.3 requires 4.4.4+; PHP 8.5 requires 4.7.0+. Upgrade to 4.7.x.               |
| 3.x                 | Unsupported legacy                  | None supported                         | Not maintained         | Report legacy status and stop framework-specific code generation until the user upgrades to CodeIgniter 4. |

CodeIgniter 4.6.x and older 4.x are override-only. They are unmaintained. They receive no fixes. Upgrade to CodeIgniter 4.7.x.

CodeIgniter 4.7 requires PHP 8.2 or newer (`^8.2`). The minimum CodeIgniter 4 version for each PHP version is:

- PHP 8.5 requires CodeIgniter 4.7.0 or later.
- PHP 8.4 requires CodeIgniter 4.6.0 or later.
- PHP 8.3 requires CodeIgniter 4.4.4 or later.
- PHP 8.2 requires CodeIgniter 4.2.11 or later.
- PHP 8.1 requires CodeIgniter 4.1.6 or later.

PHP 8.6 is unverified for CodeIgniter 4.7.x and older 4.x because CodeIgniter 4 documentation does not list PHP 8.6 support. Apply the framework and PHP compatibility protocol in `SKILL.md`.

## Naming deviations from universal rules

| Element             | CodeIgniter 4 convention                  | Example                              |
| ------------------- | ----------------------------------------- | ------------------------------------ |
| Controller          | PascalCase + optional `Controller` suffix | `User`, `UserController`             |
| Model               | PascalCase + `Model` suffix (recommended) | `UserModel`, `OrderItemModel`        |
| Entity              | PascalCase + optional `Entity` suffix     | `User`, `OrderItem`                  |
| Database table      | `snake_case` plural                       | `users`, `order_items`               |
| Database column     | `snake_case`                              | `first_name`, `created_at`           |
| Migration           | PascalCase class + timestamp prefix       | `2024-09-08-013653_AddBlogTable.php` |
| Service             | PascalCase                                | `PaymentService`                     |
| Library (custom)    | PascalCase                                | `PdfGenerator`                       |
| View file           | `snake_case`                              | `user/profile.php`                   |
| Filter (middleware) | PascalCase + optional `Filter` suffix     | `AuthFilter`, `ThrottleFilter`       |
| CLI command         | PascalCase + optional `Command` suffix    | `SendRemindersCommand`               |

Spark generators append the component suffix only when you pass `--suffix`. Without `--suffix`, the generator uses the supplied PascalCase name. The default migration filename format is `Y-m-d-His_` followed by the PascalCase class name.

## Interfaces: no suffix

CodeIgniter 4 does not enforce an interface naming convention. Apply the framework-agnostic default from `references/naming.md`: no prefix or suffix.

```php
interface UserRepository { ... }
```

## Configuration

- Use `Config\*` classes for application configuration.
- Environment variables override existing scalar configuration properties; they cannot add properties or change scalar values to arrays.
- Treat configuration objects as immutable, especially when configuration caching is used.
- For universal configuration rules, see `references/configuration.md`.

## MVC structure

```text
app/
├── Config/           # configuration classes (not .env)
├── Controllers/      # thin: validate input, call model/service, return view
│   └── Api/          # API controllers in a sub-namespace
├── Database/
│   ├── Migrations/
│   └── Seeds/
├── Entities/         # business objects (optional but recommended)
├── Filters/          # middleware
├── Libraries/        # custom reusable code
├── Models/           # extend CodeIgniter\Model
├── Services/         # domain/application logic
└── Views/
```

Keep controllers thin. Business logic goes in Services, not Models or Controllers (see `references/project-structure.md`).

## Models

Extend `CodeIgniter\Model` for standard CRUD. Declare `$table`, `$allowedFields`, and `$returnType`:

```php
class UserModel extends Model
{
    protected $table         = 'users';
    protected $primaryKey    = 'id';
    protected $allowedFields = ['name', 'email', 'status'];
    protected $returnType    = User::class;   // return entity, not array
    protected $useTimestamps = true;

    // Validation rules
    protected $validationRules = [
        'email' => 'required|valid_email|is_unique[users.email]',
        'name'  => 'required|max_length[100]',
    ];

    public function findActiveUsers(): array
    {
        return $this->where('status', 'active')->findAll();
    }
}
```

- Set a non-empty `$allowedFields` whitelist and exclude the primary key; an empty list with the default `$protectFields = true` throws `DataException::forInvalidAllowedFields` (see `references/security.md`).
- Never call `protect(false)` in application code; allow it only in testing, migrations, or seeds when necessary (see `references/security.md`).
- Use `$returnType = Entity::class` for rich domain objects. Use `'array'` only for read-only reporting queries.
- Define validation rules on the model or pass them explicitly; never rely on controller-level raw array checks alone (see `references/security.md`).

## Entities

Entities provide typed access to model data:

```php
use CodeIgniter\Entity\Entity;

class User extends Entity
{
    protected $casts = [
        'id'         => 'integer',
        'is_active'  => 'boolean',
        'created_at' => 'datetime',
    ];

    public function getDisplayName(): string
    {
        return $this->attributes['name'] ?? 'Anonymous';
    }
}
```

## Query Builder

Use the Query Builder for complex queries rather than raw SQL (see `references/security.md`):

```php
// GOOD: parameterized, chainable
$users = $db->table('users')
    ->select('users.*, roles.name as role_name')
    ->join('roles', 'roles.id = users.role_id')
    ->where('users.status', 'active')
    ->orderBy('users.name', 'ASC')
    ->get()
    ->getResultArray();

// BAD: SQL injection risk
$db->query("SELECT * FROM users WHERE status = '{$status}'");
```

For raw queries that are genuinely needed (complex aggregations), always use parameter binding (see `references/security.md`):

```php
$db->query('SELECT * FROM users WHERE status = ?', [$status]);
```

## Database transactions

Use `$db->transStart()` and `$db->transComplete()` to group database writes. Check `$db->transStatus()` and handle `false` as a failure. On CodeIgniter 4.3.0 and later, `$db->transException(true)` throws when a transaction query fails. Older 4.x overrides such as 4.1.6 and 4.2.11 use `$db->transStatus()` with explicit error handling.

Run migrations with `php spark migrate` as a separate deployment step. For universal connection, transaction, NULL, and migration rules, see `references/database.md`.

## Services

CodeIgniter 4 provides services through `Config\Services`. Create services only in controllers. Pass dependencies to models and libraries through constructors or setters. Since CodeIgniter 4.5.0, use `service()` instead of `Services::` when you pass no parameters:

```php
// Controller: acceptable
$mailer = service('email');

// Service class: prefer constructor injection
class UserService
{
    public function __construct(
        private UserModel $users,
        private \CodeIgniter\Email\Email $mailer,
    ) {}
}
```

Define custom services as static methods in `app/Config/Services.php` extending `CodeIgniter\Config\BaseService`:

```php
namespace Config;

use App\Libraries\PaymentGateway;
use CodeIgniter\Config\BaseService;

class Services extends BaseService
{
    public static function payments(bool $getShared = true): PaymentGateway
    {
        if ($getShared) {
            return static::getSharedInstance('payments');
        }

        return new PaymentGateway();
    }
}
```

In tests, inject a mock with `Config\Services::injectMock()` and clear shared instances and mocks with `Config\Services::reset()`. `CIUnitTestCase::resetServices()` calls `reset()`. Use `Config\Services::resetServicesCache()` (available from 4.6.0) after loading module service definitions dynamically.

## JSON requests and responses

CodeIgniter's `Response::setJSON()` formats values through `JSONFormatter`. For universal JSON encoding flags, depth limits, UTF-8, numbers, dates, and boundary rules, see `references/encoding.md`.

- `JSONFormatter` forces `JSON_PARTIAL_OUTPUT_ON_ERROR` in CodeIgniter 4.1.6 through 4.7.7 regardless of the `Config\Format` `$formatterOptions['application/json']` value. It also accepts `JSON_ERROR_RECURSION` without throwing. At strict JSON boundaries, encode explicitly with `JSON_THROW_ON_ERROR` and set the raw body:

```php
$json = json_encode($payload, JSON_THROW_ON_ERROR, 64);

return $this->response
    ->setBody($json)
    ->setContentType('application/json');
```

- `$this->request->getJSON()` decodes the request body with `json_decode()` and throws `HTTPException` for invalid JSON by default. Pass explicit `depth` and `$options` arguments. Pass `JSON_THROW_ON_ERROR` in `$options` when the caller catches `JsonException` instead of `HTTPException`:

```php
$payload = $this->request->getJSON(true, 64, JSON_THROW_ON_ERROR | JSON_BIGINT_AS_STRING);
```

## HTTP clients

Use CodeIgniter's `CURLRequest` service for outbound HTTP requests. For universal outbound HTTP client rules, see `references/http-clients.md`.

- Load the shared client with `service('curlrequest', $options)` and inject it into services instead of creating a new client for each call.
- Set explicit `timeout` and `connect_timeout` values. CodeIgniter defaults are `0` seconds for the total timeout and `150` seconds for the connect timeout.
- Keep `verify => true`. For a private CA, pass the CA bundle path as the `verify` value. Never set `verify => false` in application code.
- Redirects are disabled by default. If you enable `allow_redirects`, set an explicit `max`, such as `3`, and keep `protocols` limited to `['http', 'https']`. Do not enable redirects for user-controlled URLs without the checks in `references/http-clients.md`.
- `CURLRequest` does not provide retry logic. Implement bounded retries in a service wrapper only for idempotent requests or requests with idempotency keys.
- `CURLRequest` throws `HTTPException` for status codes 400 and above by default. Set `http_errors => false` only when the caller must inspect the response body.
- Keep `$shareOptions` set to `false`. On CodeIgniter 4.1.6 and 4.2.11 the application config defaults it to `true`; on 4.4.4 and later it defaults to `false`. Keeping it false prevents headers and authentication options from persisting between requests.

## Filters (middleware)

Filters run before and/or after a controller. Register in `app/Config/Filters.php`.

CodeIgniter 4 core has no authentication layer. Check the project for CodeIgniter Shield or another installed authentication provider. If Shield is installed, use `auth()->loggedIn()`. If no provider is installed, ask the developer whether to use Shield (recommended default) or an application-defined service. Do not assume an authentication API.

The `auth()` helper in the example below is provided by CodeIgniter Shield:

```php
class AuthFilter implements FilterInterface
{
    public function before(RequestInterface $request, mixed $arguments = null): RequestInterface|ResponseInterface|string|null
    {
        if (!auth()->loggedIn()) {
            return redirect()->to('/login');
        }
    }

    public function after(RequestInterface $request, ResponseInterface $response, mixed $arguments = null): ?ResponseInterface
    {
        // post-processing
    }
}
```

## Logging

For universal structured logging, metrics, and tracing rules, see `references/observability.md`. This section owns only CodeIgniter logging APIs and configuration. For secret, PII, and redaction rules, see `references/security.md` and `references/configuration.md`. For package evaluation, see `references/toolchain.md` and `references/packages.md`.

- `CodeIgniter\Log\Logger` implements `Psr\Log\LoggerInterface`. Use `log_message($level, $message, $context)` or `service('logger')`.
- Configure `Config\Logger::$threshold` and `$handlers`. The default threshold is 4 in CodeIgniter 4.1.6 and 4.2.11, and 4 in production or 9 outside production in CodeIgniter 4.4.4 and later.
- The default `FileHandler` writes plain text and does not preserve structured context. The default CodeIgniter logger does not produce structured JSON; for PSR-3 structured logging, see `references/observability.md`.
- The default logger interpolates context into the message and expands `{post_vars}`, `{get_vars}`, `{env:KEY}`, `{env}`, `{session_vars}`, `{file}`, and `{line}` in CodeIgniter 4.1.6 through 4.7.7. Pass only application-controlled literal message strings, and never pass user input as the message template. Never use these special placeholders because they can expose request, session, and environment values.

```php
<?php

declare(strict_types=1);

$orderId = 'ord_123';

log_message('info', 'Order {orderId} paid.', ['orderId' => $orderId]);
```

## Spark CLI commands

For universal CLI rules, see `references/cli-applications.md`. This section owns only CodeIgniter Spark command APIs and generator commands. For signal availability and platform guards, see `references/portability.md`. For logging, see `references/observability.md`. For untrusted input and shell execution, see `references/security.md`. For test structure, see `references/testing.md`.

Use the built-in generators:

```bash
php spark make:controller User            # User; add --suffix for UserController
php spark make:model User --suffix        # UserModel (recommended)
php spark make:entity User                # User; add --suffix for UserEntity
php spark migrate                        # run migrations
php spark db:seed UserSeeder             # seed data
php spark routes                         # inspect registered routes
```

- Spark command classes live under a PSR-4 namespace such as `app/Commands`, extend `CodeIgniter\CLI\BaseCommand`, and define `$group`, `$name`, `$description`, `$usage`, `$arguments`, and `$options` for help output.
- Implement `run(array $params)` and return an integer exit code. Use `EXIT_SUCCESS` (0) for success, `EXIT_ERROR` (1) for general runtime failure, and CodeIgniter constants such as `EXIT_USER_INPUT` (7) and `EXIT_DATABASE` (8) for application-level failures. Use exit code 2 for command-line option usage errors per `references/cli-applications.md`.
- Use `$this->call()` to invoke another Spark command.
- CodeIgniter 4.7.0 and newer provide `SignalTrait` for graceful shutdown. It requires PCNTL for signal registration and POSIX for pause and resume, disables signal handling on Windows and when PCNTL is unavailable, and provides `registerSignals()`, `isRunning()`, `shouldTerminate()`, `requestTermination()`, and `withSignalsBlocked()`. Follow `references/portability.md` for capability checks and platform behavior. On CodeIgniter 4.6.x and older, use the universal signal pattern in `references/cli-applications.md` and the capability rules in `references/portability.md`.

```php
<?php

declare(strict_types=1);

namespace App\Commands;

use CodeIgniter\CLI\BaseCommand;
use CodeIgniter\CLI\CLI;

final class ExportOrders extends BaseCommand
{
    protected $group       = 'Orders';
    protected $name        = 'orders:export';
    protected $description = 'Export orders to a CSV file.';
    protected $usage       = 'orders:export <path>';
    protected $arguments   = [
        'path' => 'Destination path.',
    ];

    public function run(array $params): int
    {
        $path = $params[0] ?? '';
        if (!is_string($path) || $path === '') {
            CLI::error('A destination path is required.');

            return 2;
        }

        // Export orders to the validated path.
        return EXIT_SUCCESS;
    }
}
```

## Toolchain (CodeIgniter)

```bash
composer require --dev "phpunit/phpunit:^10.5.16 || ^11.2"
composer require --dev phpstan/phpstan phpstan/phpstan-deprecation-rules
composer require --dev friendsofphp/php-cs-fixer
```

For PHP CS Fixer configuration and the formatting standard, see `references/toolchain.md` and `references/style.md`.

For CodeIgniter 4.5.x through 4.7.x, pin PHPUnit to the framework's declared range (`^10.5.16 || ^11.2`). Older 4.x overrides use the PHPUnit range declared by that release's `composer.json`; releases 4.1.6, 4.2.11, and 4.4.4 declare `^9.1`.

PHPStan extension for CodeIgniter 4:

```bash
composer require --dev codeigniter/phpstan-codeigniter
```

CodeIgniter-specific `phpstan.neon` settings (merge with the base configuration in `references/toolchain.md`):

```neon
includes:
    - vendor/codeigniter/phpstan-codeigniter/extension.neon
parameters:
    bootstrapFiles:
        - vendor/codeigniter4/framework/system/util_bootstrap.php
```

`codeigniter/phpstan-codeigniter` 2.x requires PHP 8.2 or later, `ext-sqlite3`, and PHPStan 2.3.5 or later. It requires `bootstrapFiles` and SQLite3 for Model and Entity schema inference. For PHP 8.1 overrides, use version 1.5.4.

Use `references/toolchain.md` for `level`, `phpVersion`, `paths`, and the deprecation rules include.

## Testing (CodeIgniter 4)

```php
use App\Models\UserModel;
use CodeIgniter\Test\CIUnitTestCase;
use CodeIgniter\Test\DatabaseTestTrait;
use CodeIgniter\Test\FeatureTestTrait;

final class UserModelTest extends CIUnitTestCase
{
    use DatabaseTestTrait;

    protected $migrate     = true;
    protected $migrateOnce = false;
    protected $refresh     = true;
    protected $seed        = 'UserSeeder';

    public function testItFindsActiveUsers(): void
    {
        $model = new UserModel();
        $users = $model->findActiveUsers();

        $this->assertCount(2, $users);
    }
}

// Feature (HTTP) test
final class UserControllerTest extends CIUnitTestCase
{
    use FeatureTestTrait;

    public function testShowReturns404ForUnknownUser(): void
    {
        $result = $this->get('/users/99999');
        $result->assertStatus(404);
    }
}
```

- Use `DatabaseTestTrait` to reset database state between tests.
- Use `FeatureTestTrait` for HTTP-level tests (controller + routing).
- Use `CIUnitTestCase` (not bare PHPUnit `TestCase`) for full CI bootstrap.
- When you override `setUp()` or `tearDown()`, call `parent::setUp()` and `parent::tearDown()` so framework and trait staging still run.
- Test Spark commands with the `command()` helper. CodeIgniter 4.5.0 and newer provides `MockInputOutput` for command input and output assertions; on older versions, use the stream filter helpers available in that release. Follow `references/cli-applications.md` for command entrypoints and exit codes and `references/testing.md` for test structure.

## Security (CodeIgniter-specific)

Follow `references/security.md` for universal security rules. The items below add CodeIgniter 4 API specifics.

- CSRF: enable the `'csrf'` alias (`CodeIgniter\Filters\CSRF`) in `$globals['before']` or `$methods` in `app/Config/Filters.php`. The filter verifies only POST, PUT, PATCH, and DELETE requests. If you use `$methods`, disable Auto Routing (Legacy). In session-based applications, set `Config\Security::$csrfProtection` to `'session'`; the default `'cookie'` does not prevent Same-site attacks. Never disable CSRF protection for convenience (see `references/security.md`).
- XSS: use `esc()` helper in views; never `echo $variable` directly (see `references/security.md`).
- SQL injection: always use the Query Builder or parameterized `$db->query()` (see `references/security.md`).
- File uploads: use `$this->request->getFile()`, then validate with `$file->isValid()`, `! $file->hasMoved()`, and `$file->getMimeType()` (not `getClientMimeType()`). Move with `$file->move($destination, $file->getRandomName())`. Use an application-controlled destination. Store uploads outside the public directory or in a CDN. Never allow the web server to execute uploaded files; block `.php` in upload directories (see `references/security.md`).
- Session: use `session()`, not `$_SESSION`. `FileHandler` requires a private, non-public, non-shared `savePath` directory. Use `DatabaseHandler`, `RedisHandler`, or `MemcachedHandler` for load-balanced or multi-server deployments; `FileHandler` does not share sessions across servers (see `references/security.md`).
