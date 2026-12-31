# Naming

## General rules

- Names convey intent. Prefer clarity over brevity. Examples: `UserRepository` not `UsrRepo`, `calculateInvoiceTotal()` not `process()`, and `isPublished` not `$flag`.
- Abbreviations and acronyms SHOULD be avoided unless widely known. Examples of accepted abbreviations and acronyms include `Http`, `Url`, `Api`, and `Db`.
- Acronyms SHOULD be treated as regular words: `HttpClient` not `HTTPClient`, `UrlParser` not `URLParser`, `ApiResponse` not `APIResponse`.

## Summary table

| Element         | Convention                             | Example                                     |
| --------------- | -------------------------------------- | ------------------------------------------- |
| Class           | PascalCase                             | `UserRepository`, `PaymentGateway`          |
| Abstract class  | PascalCase                             | `AbstractCommand`                           |
| Interface       | PascalCase                             | `Arrayable`, `HasFactory`                   |
| Trait           | PascalCase                             | `HasTimestamps`, `InteractsWithQueue`       |
| Enum            | PascalCase                             | `Status`, `PaymentMethod`                   |
| Enum case       | PascalCase                             | `Status::Pending`, `Status::Active`         |
| Enum constant   | PascalCase (recommended) or UPPER_CASE | `Status::MaxRetries`, `Status::MAX_RETRIES` |
| Method          | camelCase                              | `getUserById()`, `sendEmail()`              |
| Function        | camelCase                              | `formatCurrency()`, `parseDate()`           |
| Property        | camelCase                              | `$firstName`, `$totalAmount`                |
| Static property | camelCase                              | `$instanceCount`                            |
| Class constant  | UPPER_SNAKE_CASE                       | `MAX_RETRY_COUNT`, `DEFAULT_TIMEOUT`        |
| Global constant | UPPER_SNAKE_CASE                       | `APP_ENV`, `SITE_URL`                       |
| Variable        | camelCase                              | `$userId`, `$isActive`                      |
| Namespace       | PascalCase                             | `App\Services\Payment`                      |

## Interfaces

The framework-agnostic default is no prefix or suffix. Express what the type _is_ or _can do_. PSR and PER coding standards do not prescribe an interface suffix.

```php
// GOOD: expresses a capability
interface Repository { ... }
interface Stringable { ... }
interface HasFactory { ... }
interface CanResetPassword { ... }

// BAD: redundant prefix/suffix
interface IRepository { ... }
interface RepositoryInterface { ... }
```

Follow the active framework reference file (`references/frameworks/laravel.md`, `references/frameworks/symfony.md`, or `references/frameworks/codeigniter.md`) for framework-specific naming overrides.

## Boolean-returning methods and properties

Prefix with `is`, `has`, `can`, `should`, or `needs`:

```php
public function isActive(): bool { ... }
public function hasPermission(string $ability): bool { ... }
public bool $canPublish;
```

## Collections and aggregates

Use plural nouns:

```php
$users = $repository->findAll();
$activePermissions = $user->permissions()->active()->get();
```

## Event classes

Name events in the past tense (they describe something that happened):

```php
class UserRegistered { ... }
class OrderShipped { ... }
class PaymentFailed { ... }
```

## Listeners, jobs, and handlers

Name with a verb phrase:

```php
class SendWelcomeEmail { ... }     // listener / job
class ProcessPaymentRefund { ... } // job
class HandleUserDeleted { ... }    // handler
```

## Exceptions

Always suffix with `Exception`:

```php
class UserNotFoundException extends RuntimeException { ... }
class InvalidTokenException extends DomainException { ... }
```

## Parameters and local variables

Use intention-revealing names. Single-letter variables are acceptable only in tight loops or well-known mathematical contexts:

```php
// GOOD
foreach ($users as $user) { ... }

// BAD
foreach ($users as $u) { ... }

// OK: conventional loop index
for ($i = 0; $i < $count; $i++) { ... }
```

Avoid generic names (`$data`, `$info`, `$stuff`, `$temp`, `$result`) unless the variable genuinely has no more specific meaning.

## Underscore prefixes

Never use a leading underscore to signal protected or private visibility on properties, constants, or methods. Declare visibility explicitly with `public`, `protected`, or `private`; see `references/style.md` for declaration formatting. Method names beginning with `__` are reserved for PHP magic methods.

## Namespace conventions

Use PascalCase for namespace segments. The first segment is the vendor or organization name.

```php
namespace App\Http\Controllers;
namespace App\Domain\Payment\Services;
namespace Vendor\Package\Exceptions;
```

See `references/project-structure.md` for PSR-4 layout and file naming rules.

## Test naming

See `references/testing.md` for test class and test method naming.
