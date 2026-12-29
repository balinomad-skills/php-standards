# Project Structure

## Standard layout (framework-agnostic)

```text
project/
├── composer.json
├── composer.lock
├── .env.example              # template only: no real secrets
├── .gitignore
├── phpunit.xml
├── phpstan.neon
├── .php-cs-fixer.php
├── src/                      # application source (PSR-4 root)
│   ├── Domain/               # business logic: no framework dependencies
│   │   ├── User/
│   │   │   ├── User.php
│   │   │   ├── UserId.php
│   │   │   └── UserRepository.php   # interface
│   │   └── Payment/
│   ├── Application/          # use cases / application services
│   ├── Infrastructure/       # DB, HTTP, queues, third-party adapters
│   │   └── Persistence/
│   │       └── DoctrineUserRepository.php  # implements Domain\UserRepository
│   └── Http/                 # controllers, middleware, requests, resources
│       ├── Controllers/
│       ├── Middleware/
│       └── Requests/
├── tests/
│   ├── Unit/                 # mirrors src/ structure
│   ├── Integration/
│   └── Feature/
├── config/
├── public/                   # web server document root
│   └── index.php
├── resources/                # views, lang, assets
└── storage/                  # writable at runtime, never in VCS
```

## Laravel layout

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

## PSR-4 autoloading

Declare the autoload root in `composer.json`:

```json
{
	"autoload": {
		"psr-4": {
			"App\\": "src/"
		}
	},
	"autoload-dev": {
		"psr-4": {
			"Tests\\": "tests/"
		}
	}
}
```

Rules:

- One class (interface, trait, enum) per file.
- The filename MUST match the class name exactly, including case.
- The namespace MUST reflect the filesystem path from the PSR-4 root.

```text
src/Domain/User/UserRepository.php → namespace App\Domain\User; class UserRepository
```

## composer.json best practices

```json
{
	"name": "vendor/package",
	"description": "Short, clear description",
	"type": "project",
	"license": "MIT",
	"require": {
		"php": "^8.3"
	},
	"require-dev": {
		"phpunit/phpunit": "^12.5",
		"phpstan/phpstan": "^2.4",
		"friendsofphp/php-cs-fixer": "^3.95"
	},
	"scripts": {
		"test": "phpunit",
		"analyze": "phpstan analyse",
		"format": "php-cs-fixer fix"
	}
}
```

- Pin a minimum PHP version in `require.php`.
- Keep dev tools in `require-dev`, not `require`.
- Commit `composer.lock`; never commit `vendor/`.
- For CI checks, see `references/ci.md`.
- For package selection, license review, and dependency hygiene, see `references/packages.md`.

## One class per file

Every class, interface, trait, and enum lives in its own file with a filename that matches the class name:

```text
UserService.php     → class UserService
UserRepository.php  → interface UserRepository
HasTimestamps.php   → trait HasTimestamps
Status.php          → enum Status
```

## Separation of concerns

- **Domain layer**: Pure PHP, no framework imports, no ORM, no HTTP. Contains entities, value objects, domain events, repository interfaces.
- **Application layer**: Orchestrates domain objects. May import domain and infrastructure interfaces. No HTTP.
- **Infrastructure layer**: Framework code, DB adapters, queue drivers, email, third-party APIs.
- **HTTP layer**: Controllers, middleware. Thin: delegates to application services; does not contain business logic.

Domain code must never import from Infrastructure. Dependency inversion: the domain defines interfaces; infrastructure implements them.

## Design principles

- Give each class a single, clear responsibility.
- Do not duplicate logic across methods or classes.
- Inject dependencies through constructor arguments instead of instantiating services inside business logic.
- Avoid `static` calls to non-trivial logic.
- Follow the Law of Demeter and avoid chains such as `$a->getB()->getC()->doSomething()`.

## Configuration

For configuration management, see `references/configuration.md`.

## Entry point

`public/index.php` is the only publicly accessible PHP file. All other `.php` files MUST live outside the document root.
