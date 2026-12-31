# Laravel Conventions

## Version policy

Baseline prompt default: **Laravel 13**. New-project recommendation: **Laravel 13**.

| Laravel        | Status                               | Supported PHP  | Support window                                           | Notes                                                                                                                |
| -------------- | ------------------------------------ | -------------- | -------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| 13.x           | Baseline; new-project target         | 8.3 to 8.6     | Bug fixes to Q3 2027; security fixes to 2028-03-17       | Use `$fillable` or `#[Fillable]`; `PreventRequestForgery`; `#[Scope]`; `larastan/larastan`.                          |
| 12.x           | Override only; security-only warning | 8.2 to 8.5     | Bug fixes ended 2026-08-13; security fixes to 2027-02-24 | Use `$fillable`; `ValidateCsrfToken`; `#[Scope]` from 12.4; legacy `scope` prefix in 12.0 to 12.3; no `#[Fillable]`. |
| 11.x and older | Unsupported; end of life             | None supported | Laravel 11 end of life 2026-03-12                        | Report end of life and stop code generation until the user chooses a supported version.                              |

Laravel 12 is override-only. It is older than the Laravel 13 baseline and receives security fixes only. Upgrade to Laravel 13 when the project PHP version allows it.

Laravel 13 supports PHP 8.3 to 8.6. Laravel 12 supports PHP 8.2 to 8.5. PHP 8.1 cannot run a supported Laravel version.

## Naming deviations from universal rules

Follow `references/naming.md` for universal naming rules; the table and interface section below record Laravel-specific deviations.

| Element             | Laravel convention            | Note                                       |
| ------------------- | ----------------------------- | ------------------------------------------ |
| Database columns    | `snake_case`                  | e.g. `first_name`, `created_at`            |
| Database tables     | `snake_case` plural           | e.g. `users`, `order_items`                |
| Eloquent model      | PascalCase singular           | e.g. `User`, `OrderItem`                   |
| Migration file      | `snake_case` timestamp prefix | `2024_01_15_000000_create_users_table.php` |
| Route name          | `dot.notation`                | `users.index`, `admin.users.show`          |
| Config key          | `snake_case`                  | `config('app.debug')`                      |
| Blade view file     | `snake_case` or `kebab-case`  | `user_profile.blade.php`                   |
| Policy class        | PascalCase + `Policy`         | `UserPolicy`, `OrderPolicy`                |
| Observer class      | PascalCase + `Observer`       | `UserObserver`                             |
| Rule class          | PascalCase                    | `ValidPhoneNumber`                         |
| Form Request        | PascalCase + `Request`        | `StoreUserRequest`                         |
| API Resource        | PascalCase + `Resource`       | `UserResource`                             |
| Resource Collection | PascalCase + `Collection`     | `UserCollection`                           |

## Interfaces: no suffix (Laravel convention)

```php
// GOOD
interface UserRepository { ... }
interface PaymentGateway { ... }

// BAD in Laravel
interface UserRepositoryInterface { ... }
```

## Project layout

Follow `references/project-structure.md` for the framework-agnostic layout and separation of concerns; the tree below records Laravel-specific directories.

```text
laravel-app/
├── app/
│   ├── Console/              # Artisan commands
│   ├── Exceptions/           # custom exception classes
│   ├── Http/
│   │   ├── Controllers/
│   │   ├── Middleware/
│   │   ├── Requests/         # Form Request validation classes
│   │   └── Resources/        # API resource transformers
│   ├── Models/               # Eloquent models
│   ├── Providers/            # Service providers
│   └── Services/             # Domain/application services
├── config/
├── database/
│   ├── factories/
│   ├── migrations/
│   └── seeders/
├── public/
├── resources/
│   ├── views/
│   └── lang/
├── routes/
│   ├── api.php
│   └── web.php
├── storage/
└── tests/
    ├── Feature/
    └── Unit/
```

## Configuration

- Store application configuration in `config/*.php` files.
- Use `config('key')` in application code.
- Call `env()` only in configuration files because `.env` is not loaded after `config:cache`.
- For universal configuration rules, see `references/configuration.md`.

For multi-server session storage, configure `SESSION_DRIVER=redis` (see `references/performance.md`):

```ini
SESSION_DRIVER=redis
```

## Eloquent and database

Prefer Eloquent for application queries. Use the Query Builder for complex aggregations. Use raw PDO via `DB::statement()` only for DDL and bulk operations.

- Use `DB::transaction()` for multi-statement writes that must succeed or fail together.
- Run migrations with `php artisan migrate` as a separate deployment step.
- For universal connection, transaction, NULL, and migration rules, see `references/database.md`.

Use eager loading to prevent N+1 queries (see `references/performance.md`):

```php
// GOOD: Eloquent with eager loading to prevent N+1
$orders = Order::with(['customer', 'items.product'])
    ->whereStatus(Status::Pending)
    ->latest()
    ->paginate(25);

// BAD: N+1
$orders = Order::all();
foreach ($orders as $order) {
    echo $order->customer->name; // query per iteration
}
```

Process large result sets in chunks with `chunkById()` and dispatch slow per-row work to queued jobs (see `references/performance.md`):

```php
use Illuminate\Support\Collection;

User::query()->chunkById(500, function (Collection $users) {
    foreach ($users as $user) {
        dispatch(new SendReminderJob($user));
    }
});
```

- Use `->sole()` instead of `->first()` when exactly one result is expected.
- Use `->firstOrFail()` / `->findOrFail()` to throw a 404 automatically.
- Scope frequently-used query conditions with local scopes. Laravel 12.4 and later 12.x releases and Laravel 13 support `#[Scope]` on a protected method. Laravel 12.0 to 12.3 use the legacy `public function scopeActive(Builder $query): void` prefix.

```php
use Illuminate\Database\Eloquent\Attributes\Scope;

#[Scope]
protected function active(Builder $query): void
{
    $query->where('status', Status::Active);
}
```

## Form Requests for validation

Follow `references/security.md` for universal input validation and sanitization rules.

Move validation out of controllers into dedicated Form Request classes:

```php
// GOOD: validation in its own class
class StoreUserRequest extends FormRequest
{
    public function rules(): array
    {
        return [
            'email'    => ['required', 'email', 'max:255', 'unique:users'],
            'password' => ['required', 'min:12', 'confirmed'],
            'name'     => ['required', 'string', 'max:100'],
        ];
    }

    public function authorize(): bool
    {
        return true;
    }
}

// GOOD: controller receives a validated, typed object
public function store(StoreUserRequest $request): RedirectResponse
{
    User::create($request->validated());
    return redirect()->route('users.index');
}
```

Laravel Form Requests validate parsed request input. `$request->json()` decodes the request body into request input and converts malformed JSON into an empty input set without throwing `JsonException`. When the contract requires an explicit malformed-JSON error, decode the raw body before validation:

```php
$payload = json_decode($request->getContent(), true, 64, JSON_THROW_ON_ERROR);
```

For universal JSON decoding and boundary rules, see `references/encoding.md`.

## API Resources

API Resources own Laravel JSON response shaping. For universal JSON encoding flags, numbers, dates, and boundary rules, see `references/encoding.md`.

Always wrap API responses in Resource classes; never return Eloquent models directly:

```php
class UserResource extends JsonResource
{
    public function toArray(Request $request): array
    {
        return [
            'id'         => $this->id,
            'name'       => $this->name,
            'email'      => $this->email,
            'created_at' => $this->created_at->toISOString(),
        ];
    }
}

// Controller
return new UserResource($user);
return UserResource::collection($users);
```

## Service classes

Controllers must be thin. Business logic goes in Service classes (see `references/project-structure.md`):

```php
// GOOD: controller delegates to a service
class UserController extends Controller
{
    public function __construct(private UserService $users) {}

    public function store(StoreUserRequest $request): UserResource
    {
        $user = $this->users->create($request->validated());
        return new UserResource($user);
    }
}
```

Avoid `App\Http\Controllers\*` reaching into database queries directly.

## Dependency injection

Use the service container for dependency injection. Bind interfaces to implementations in a Service Provider:

```php
// AppServiceProvider
public function register(): void
{
    $this->app->bind(
        \App\Contracts\PaymentGateway::class,
        \App\Services\StripePaymentGateway::class,
    );
}
```

Inject via constructor, not `app()` or `resolve()` in business logic.

## HTTP clients

Use Laravel's `Http` client for outbound requests. For universal outbound HTTP client rules, see `references/http-clients.md`.

- Set explicit timeouts with `Http::timeout()` and `Http::connectTimeout()`. Laravel defaults are 30 seconds total and 10 seconds connect.
- Configure defaults for all requests with `Http::globalOptions()` in `AppServiceProvider::boot()`, or wrap a configured client in a dedicated service.
- Use `withoutRedirecting()` or `maxRedirects()` to enforce the redirect policy. Use `withOptions(['allow_redirects' => false])` when redirects are disabled globally.
- Keep TLS verification enabled. Never use `withoutVerifying()` outside tests. Use `withOptions(['verify' => ...])` only to select a trusted CA bundle, not to disable verification.
- Use `retry()` with the `$when` callback to restrict retries to transient failures and idempotent requests. Without `$when`, Laravel retries failed responses.
- Use `Http::pool()` for concurrent independent requests.
- Laravel does not throw on 4xx or 5xx responses by default. Call `throw()` or check `successful()`, `clientError()`, or `serverError()`.

## Jobs and queues

Slow operations (email, PDF, third-party API calls) MUST be dispatched as queued jobs (see `references/performance.md`). Never block the HTTP response cycle:

```php
// GOOD
SendWelcomeEmail::dispatch($user)->onQueue('emails');

// BAD: blocks the HTTP response
Mail::to($user)->send(new WelcomeMail($user));
```

Use Laravel Horizon for Redis queue monitoring in production. Horizon requires a Redis queue connection and is not compatible with Redis Cluster.

## Events and Listeners

Prefer events for decoupling side effects:

```php
// Fire event; listeners handle side effects
OrderShipped::dispatch($order);

// Listener (auto-discovered from app/Listeners)
class SendShipmentNotification implements ShouldQueue
{
    public function handle(OrderShipped $event): void
    {
        $event->order->customer->notify(new ShipmentNotification($event->order));
    }
}
```

Register listeners manually with `Event::listen()` in `AppServiceProvider::boot()`.

## Logging

For universal structured logging, metrics, and tracing rules, see `references/observability.md`. This section owns only Laravel logging APIs and configuration.

- Inject `Psr\Log\LoggerInterface` in services and domain code. Laravel 12 and 13 bind it to `Illuminate\Log\LogManager`. The `Log` facade is a Laravel API convention for entry points such as controllers, middleware, and jobs, and must not replace injected loggers in domain services.
- Configure channels in `config/logging.php`. Laravel logging uses Monolog. Use `Log::withContext()` for request-scoped context and `Log::withoutContext()` to clear it. When using `Log::shareContext()` across channels, clear it with `Log::withoutContext()` and `Log::flushSharedContext()`. In long-running workers, clear request-scoped context between requests and jobs. For queued jobs, add job context with job middleware.
- Use a channel `tap` to install `Monolog\Formatter\JsonFormatter` for structured production logs. The `tap` class receives the channel logger and replaces the formatter on each handler.

```php
<?php

declare(strict_types=1);

namespace App\Logging;

use Illuminate\Log\Logger;
use Monolog\Formatter\JsonFormatter;

final class JsonLogFormatter
{
    public function __invoke(Logger $logger): void
    {
        foreach ($logger->getHandlers() as $handler) {
            $handler->setFormatter(new JsonFormatter());
        }
    }
}
```

```php
<?php

declare(strict_types=1);

// config/logging.php
return [
    'channels' => [
        'single' => [
            'driver' => 'single',
            'tap' => [App\Logging\JsonLogFormatter::class],
            'path' => storage_path('logs/laravel.log'),
            'level' => env('LOG_LEVEL', 'info'),
        ],
    ],
];
```

```php
<?php

declare(strict_types=1);

use Illuminate\Support\Facades\Log;

$orderId = 'ord_123';

Log::info('Order {orderId} paid.', ['orderId' => $orderId]);
```

## Console commands (Laravel)

For universal CLI rules, see `references/cli-applications.md`. This section owns only Laravel Artisan command APIs and conventions.

- Keep commands in `app/Console/Commands` and delegate business logic to services as described in `references/project-structure.md`.
- Laravel 13 defines the command signature and description with `#[Signature]` and `#[Description]` attributes from `Illuminate\Console\Attributes`. Laravel 12 uses protected `$signature` and `$description` properties and does not provide those attributes.
- `handle()` runs the command. Returning `void` exits with code 0; return an integer to set the exit code. Call `fail()` to end the command with code 1.
- Use `$this->trap()` for graceful shutdown signals such as `SIGTERM` and `SIGINT`. For signal availability, follow `references/portability.md`.
- `Artisan::call()` returns the command exit code when one command invokes another.

```php
<?php

declare(strict_types=1);

namespace App\Console\Commands;

use App\Services\OrderExporter;
use Illuminate\Console\Attributes\Description;
use Illuminate\Console\Attributes\Signature;
use Illuminate\Console\Command;

#[Signature('orders:export {path}')]
#[Description('Export orders to a CSV file')]
final class ExportOrders extends Command
{
    public function handle(OrderExporter $exporter): int
    {
        $path = $this->argument('path');
        if (!is_string($path) || $path === '') {
            $this->getOutput()->getErrorStyle()->error('A destination path is required.');

            return 2;
        }

        $exporter->export($path);

        return 0;
    }
}
```

## Toolchain (Laravel)

| Tool           | Laravel recommendation                                           |
| -------------- | ---------------------------------------------------------------- |
| `php-cs-fixer` | **Laravel Pint** (`laravel/pint`) - wraps PHP CS Fixer           |
| `phpstan`      | **Larastan** (`larastan/larastan`) - PHPStan + Laravel extension |
| `phpunit`      | **Pest** (`pestphp/pest`) - recommended in the Laravel ecosystem |

These entries are recommendations, not overrides of the universal formatting rules in `references/style.md` or the toolchain guidance in `references/toolchain.md`. For any project with formatter configuration or a declared style standard, follow `references/style.md` and use any project `pint.json` or other formatter configuration. For a new Laravel project with no formatter configuration or declared style standard, use `vendor/bin/pint --preset psr12` or `vendor/bin/pint --preset per`, or set the `preset` in `pint.json`.

```bash
composer require --dev laravel/pint larastan/larastan pestphp/pest
vendor/bin/pint                  # format
vendor/bin/phpstan analyse       # analyze
php artisan test                 # run tests (wraps PHPUnit/Pest)
```

For the base PHPStan configuration (`level`, `phpVersion`, `paths`, and the deprecation rules include), see `references/toolchain.md`. Add the Larastan extension include and the Laravel `paths` override in `phpstan.neon`:

```neon
includes:
    - vendor/larastan/larastan/extension.neon
parameters:
    paths:
        - app
```

## Testing (Laravel)

Follow `references/testing.md` for universal test structure and test isolation rules.

Use Pest with Laravel's test helpers:

```php
it('creates a user', function (): void {
    $response = $this->postJson('/api/users', [
        'name'  => 'Alice',
        'email' => 'alice@example.com',
    ]);

    $response->assertCreated()
             ->assertJsonPath('data.email', 'alice@example.com');

    $this->assertDatabaseHas('users', ['email' => 'alice@example.com']);
});
```

- Use `RefreshDatabase` (or `LazilyRefreshDatabase`) or `DatabaseTransactions` to reset state.
- Use model factories for test data; never raw SQL inserts.
- Use `actingAs($user)` for authenticated requests.
- Test jobs, events, and notifications with `Queue::fake()`, `Event::fake()`, `Notification::fake()`.
- Test Artisan commands with `$this->artisan('orders:export', ['path' => $path])`, `expectsOutput()`, and `assertExitCode()`. `Artisan::call()` also returns the command exit code. Follow `references/cli-applications.md` for command entrypoints and exit codes.

## Security (Laravel-specific)

Follow `references/security.md` for universal security rules. The items below add Laravel API specifics.

- CSRF and request-forgery protection: Laravel 12 uses `ValidateCsrfToken` in the `web` middleware group; Laravel 13 uses `PreventRequestForgery`, which also checks `Sec-Fetch-Site`. API routes use Sanctum or token auth instead.
- Mass assignment: Laravel 12 and 13 define mass-assignable attributes with `$fillable`; Laravel 13 also supports `#[Fillable]`, and Laravel 12 has no `#[Fillable]` attribute. Never use `$guarded = []` or `#[Unguarded]`.
- Blade auto-escaping: `{{ }}` escapes output with `htmlspecialchars()` by default. Never use `{!! !!}` for untrusted content.
- Security headers: set the required security headers in middleware or at the web server.
- SQL: use Eloquent or a parameterized query builder. Never use raw string interpolation in `DB::select()`.
- File uploads: use `Storage::putFile()` with a disk outside the document root. Validate the MIME type from file contents with the `mimetypes:` or `mimes:` rule. `Storage::putFile()` generates the filename server-side; never derive a `putFileAs()` or `storeAs()` filename from user input. Never allow script execution in the upload directory.

For raw SQL, bind parameters:

```php
// BAD
DB::select("SELECT * FROM users WHERE id = {$id}");

// GOOD
DB::select('SELECT * FROM users WHERE id = ?', [$id]);
```

Whitelist only intended attributes when filling a model:

```php
$user->fill($request->only(['name', 'email', 'bio']));
```
