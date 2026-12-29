# Symfony Conventions

## Version policy

Baseline prompt default: **Symfony 7.4 LTS**. New-project recommendation: **Symfony 8.2**.

| Symfony                                    | Status                                  | Supported PHP  | Support window                                                 | Notes                                                                                   |
| ------------------------------------------ | --------------------------------------- | -------------- | -------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| 8.2.x                                      | New-project target                      | 8.4.1 to 8.6   | Bug and security fixes to July 2027                            | Current stable; use when the project PHP version is 8.4.1 or newer.                     |
| 8.1.x                                      | Override only; near-end-of-life warning | 8.4.1 to 8.6   | Bug and security fixes to January 2027                         | Upgrade to 8.2.x when possible.                                                         |
| 7.4 LTS                                    | Baseline                                | 8.2 to 8.6     | Bug fixes to November 2028; security fixes to November 2029    | Default baseline and long-term support line.                                            |
| 6.4 LTS                                    | Override only; security-only warning    | 8.1 to 8.6     | Bug fixes ended November 2026; security fixes to November 2027 | Upgrade to 7.4 LTS when possible.                                                       |
| 8.0 and older (except 7.4 LTS and 6.4 LTS) | Unsupported; end of life                | None supported | Symfony 8.0 end of life July 2026                              | Report end of life and stop code generation until the user chooses a supported version. |

Symfony 8.1 is override-only. It is near end of life and receives bug and security fixes until January 2027. Upgrade to Symfony 8.2 when the project PHP version allows it.

Symfony 6.4 LTS is override-only. It receives security fixes until November 2027. Upgrade to Symfony 7.4 LTS when possible.

Symfony 8.2 and 8.1 require PHP 8.4.1 or newer. Symfony 7.4 LTS requires PHP 8.2 or newer. Symfony 6.4 LTS requires PHP 8.1 or newer.

## Naming deviations from universal rules

Follow `references/naming.md` for universal naming rules; the table and interface section below record Symfony-specific deviations.

| Element               | Symfony convention                    | Note                                                 |
| --------------------- | ------------------------------------- | ---------------------------------------------------- |
| Interface             | PascalCase + `Interface` suffix       | `UserRepositoryInterface`                            |
| Trait                 | PascalCase + `Trait` suffix           | `HasTimestampsTrait`                                 |
| Abstract class        | `Abstract` prefix                     | `AbstractController`                                 |
| Service id (YAML/XML) | `App\Service\PaymentService` (FQCN)   | autowiring default                                   |
| Route name            | `snake_case` or `app_resource_action` | `app_user_show`                                      |
| Database column       | `snake_case`                          | DoctrineBundle recipe sets `underscore_number_aware` |
| Twig template         | `snake_case` with `.html.twig`        | `user/profile.html.twig`                             |
| Console command name  | `app:verb-noun` kebab-case            | `app:send-reminders`                                 |
| Form type class       | PascalCase + `Type`                   | `UserType`, `OrderFilterType`                        |
| Voter class           | PascalCase + `Voter`                  | `PostVoter`                                          |
| Event subscriber      | PascalCase + `Subscriber`             | `KernelSubscriber`                                   |
| DTO                   | PascalCase                            | `CreateUserDto`, `OrderSummaryDto`                   |

## Interfaces: `Interface` suffix (Symfony convention)

```php
// GOOD: Symfony convention; mirrors framework naming (LoggerInterface, etc.)
interface UserRepositoryInterface { ... }
interface MailSenderInterface { ... }
interface PaymentGatewayInterface { ... }

// BAD in a Symfony project
interface UserRepository { ... }
```

## Configuration

- Use container parameters and `%env(...)%` in service configuration.
- Real environment variables override values from `.env`.
- For universal configuration rules, see `references/configuration.md`.

For multi-server session storage, register a session handler service and configure `framework.session.handler_id` (see `references/performance.md`):

```yaml
framework:
    session:
        handler_id: Symfony\Component\HttpFoundation\Session\Storage\Handler\RedisSessionHandler
```

## Doctrine ORM

Prefer Doctrine entities with PHP attributes over YAML or XML mapping. MakerBundle 1.44 and later only supports entities using PHP attributes.

```php
#[ORM\Entity(repositoryClass: UserRepository::class)]
#[ORM\Table(name: 'users')]
class User
{
    #[ORM\Id]
    #[ORM\GeneratedValue]
    #[ORM\Column]
    private ?int $id = null;

    #[ORM\Column(length: 254, unique: true)]
    private string $email;

    public function getId(): ?int { return $this->id; }
    public function getEmail(): string { return $this->email; }
    public function setEmail(string $email): static
    {
        $this->email = $email;
        return $this;
    }
}
```

- Entities MUST NOT depend on the framework or HTTP layer (see `references/project-structure.md`).
- Never inject `EntityManagerInterface` into a controller; delegate to a repository or service.
- Use repositories for all query logic; keep them behind an interface:

```php
interface UserRepositoryInterface
{
    public function findByEmail(string $email): ?User;
    /** @return list<User> */
    public function findActiveUsers(): array;
}
```

- Use `EntityManagerInterface::wrapInTransaction()` for Doctrine ORM transactions and `Doctrine\DBAL\Connection::transactional()` for DBAL operations.
- Use Doctrine Migrations for schema changes and run migrations as a separate deployment step.
- For universal connection, transaction, NULL, and migration rules, see `references/database.md`.

## Dependency injection and services

All services are wired via Symfony's autowiring by default. Explicit bindings go in `config/services.yaml`:

```yaml
services:
  App\Repository\UserRepositoryInterface:
    class: App\Repository\DoctrineUserRepository

  App\Service\PaymentGatewayInterface:
    class: App\Service\StripeGateway
    arguments:
      $apiKey: "%env(STRIPE_SECRET_KEY)%"
```

- Inject dependencies via constructor only. Never use `$this->container->get()`.
- Services MUST be immutable after construction (constructor injection only, no setter injection for required dependencies).
- Mark services as `private` unless they need to be public (they should be private by default with autowiring).

## Controllers

Controllers should be thin and contain no business logic (see `references/project-structure.md`):

```php
#[Route('/users', name: 'app_user_')]
class UserController extends AbstractController
{
    public function __construct(
        private UserServiceInterface $userService,
    ) {}

    #[Route('/{id}', name: 'show', methods: ['GET'])]
    public function show(int $id): JsonResponse
    {
        $user = $this->userService->findOrFail($id);

        return $this->json([
            'id'    => $user->getId(),
            'email' => $user->getEmail(),
        ]);
    }
}
```

Use `#[Route]` PHP attributes (not YAML/XML) for route definitions. For JSON response rules, see `references/encoding.md`.

## JSON responses and serialization

`AbstractController::json()` uses `SerializerInterface` when the serializer service is enabled and uses `json_encode()` otherwise. The default serializer normalizes all readable properties and getter methods unless metadata or context excludes them.

- Return response DTOs or explicit arrays, not Doctrine entities:

```php
// GOOD: explicit response fields
return $this->json(new UserResponse($user->getId(), $user->getEmail()));

// BAD: serializing a Doctrine entity can expose internal fields, getters, and associations
return $this->json($user);
```

- Control serialized fields with `#[Groups]`, `#[Ignore]`, or serializer context. Configure date formatting with `#[Context]` and `DateTimeNormalizer::FORMAT_KEY`, or map dates explicitly in the DTO:

```php
use Symfony\Component\Serializer\Attribute\Context;
use Symfony\Component\Serializer\Attribute\Groups;
use Symfony\Component\Serializer\Attribute\Ignore;
use Symfony\Component\Serializer\Normalizer\DateTimeNormalizer;

final class UserResponse
{
    #[Groups(['public'])]
    public string $email;

    #[Ignore]
    public string $passwordHash;

    #[Context([DateTimeNormalizer::FORMAT_KEY => \DateTimeInterface::ATOM])]
    public \DateTimeImmutable $createdAt;
}
```

- Use `#[MapRequestPayload]` on a DTO argument to map and validate a JSON request payload. Declare the route format as `json` so validation errors render as JSON:

```php
#[Route('/users', name: 'app_user_', format: 'json')]
public function create(#[MapRequestPayload] CreateUserDto $dto): JsonResponse
{
    ...
}
```

- Set `allow_extra_attributes` to `false` in serializer context when the contract rejects unknown fields. Example: set `framework.serializer.default_context.allow_extra_attributes: false` in application config, or pass the context to `serialize()` or `deserialize()`.

For universal JSON encoding flags, depth limits, UTF-8, numbers, dates, and boundary rules, see `references/encoding.md`.

## Forms

Follow `references/security.md` for universal input validation and sanitization rules.

Use Symfony Form types for HTML forms and complex input validation:

```php
class UserType extends AbstractType
{
    public function buildForm(FormBuilderInterface $builder, array $options): void
    {
        $builder
            ->add('email', EmailType::class)
            ->add('name', TextType::class, ['constraints' => [new NotBlank()]]);
    }

    public function configureOptions(OptionsResolver $resolver): void
    {
        $resolver->setDefaults(['data_class' => User::class]);
    }
}
```

For API endpoints, validate directly with the Validator component. Inject `ValidatorInterface` through a constructor dependency or an action argument:

```php
public function create(ValidatorInterface $validator): JsonResponse
{
    $violations = $validator->validate($dto);
    if (count($violations) > 0) {
        throw new ValidationFailedException($dto, $violations);
    }
}
```

On Symfony 8.2, an uncaught `ValidationFailedException` renders HTTP 422. On Symfony 7.4, 8.1, and 6.4, handle the exception explicitly. Otherwise, it renders HTTP 500.

## Messenger (queues and async)

Use Symfony Messenger for async operations:

```php
// Message (DTO)
final class SendWelcomeEmailMessage
{
    public function __construct(public readonly int $userId) {}
}

// Handler
#[AsMessageHandler]
final class SendWelcomeEmailHandler
{
    public function __invoke(SendWelcomeEmailMessage $message): void
    {
        // send email
    }
}

// Dispatch
$this->messageBus->dispatch(new SendWelcomeEmailMessage($user->getId()));
```

Configure transports in `config/packages/messenger.yaml` with the `async` transport for slow operations (see `references/performance.md`).

## HTTP clients

Use Symfony HttpClient for outbound requests. Inject `Symfony\Contracts\HttpClient\HttpClientInterface`, and configure scoped clients under `framework.http_client.scoped_clients` when services need different base URIs or options. For universal outbound HTTP client rules, see `references/http-clients.md`.

- Set `timeout` for the idle timeout and `max_duration` for the total request duration in client defaults or per request. `timeout` defaults to `default_socket_timeout`, and `max_duration` defaults to unlimited.
- Keep `verify_peer` and `verify_host` enabled. Both default to true. Configure `cafile` or `capath` for a private trust store instead of disabling verification.
- Configure `max_redirects` explicitly. Use `0` to disable redirects. Symfony does not forward `Authorization` or `Cookie` headers to a different origin on redirects.
- Decorate clients that accept user-provided URLs with `NoPrivateNetworkHttpClient`. It blocks private networks by default. When the application uses an HTTP proxy, the proxy must enforce destination blocking because the decorator cannot check the proxy's destination.
- Use `RetryableHttpClient` or `framework.http_client.default_options.retry_failed` when retries are required. When enabled, the default retry strategy retries configured transient statuses and idempotent methods with exponential backoff.
- Use `Psr18Client` only when the application requires a PSR-18 `ClientInterface`. Use `HttpClientInterface` inside Symfony applications.

## Security component

Use Symfony Security voters for access control, not inline permission checks. With `autoconfigure: true`, classes that implement `VoterInterface` receive the `security.voter` tag automatically:

```php
final class PostVoter extends Voter
{
    protected function supports(string $attribute, mixed $subject): bool
    {
        return $attribute === 'EDIT' && $subject instanceof Post;
    }

    protected function voteOnAttribute(string $attribute, mixed $subject, TokenInterface $token, ?Vote $vote = null): bool
    {
        $user = $token->getUser();
        return $subject->getAuthor() === $user;
    }
}

// Controller
$this->denyAccessUnlessGranted('EDIT', $post);
```

Symfony 7.4, 8.1, and 8.2 accept the four-parameter `voteOnAttribute()` signature. Symfony 8.1 and 8.2 require the fourth parameter because the abstract method declares it. On Symfony 6.4, use the three-parameter signature `(string $attribute, mixed $subject, TokenInterface $token): bool`. The `Vote` class does not exist in Symfony 6.4.

## Logging

For universal structured logging, metrics, and tracing rules, see `references/observability.md`. This section owns only Symfony logging APIs and configuration.

- Inject `Psr\Log\LoggerInterface`. Symfony's minimal PSR-3 `Logger` defaults to ERROR for `null`, `php://stdout`, or `php://stderr` output and WARNING for other output streams; `SHELL_VERBOSITY` changes the minimum level. `ConsoleLogger` writes ERROR and above to the console error output when available and applies output verbosity to lower levels.
- Install `symfony/monolog-bundle` when handlers, channels, or JSON formatting are required. Use `monolog.formatter.json` for JSON log entries.
- Use `symfony/monolog-bundle` 3.11.x for Symfony 6.4 and PHP 8.1, and 4.1.x for Symfony 7.3 or newer and PHP 8.2 or newer.
- `#[WithMonologChannel]` requires Monolog 3.5.0 or later. Using the attribute on constructor arguments requires MonologBundle 4.1 or later, so it is unavailable on Symfony 6.4 with MonologBundle 3.11.x.
- In long-running processes, call `reset()` on the Monolog logger between jobs and tasks.

```php
<?php

declare(strict_types=1);

use Psr\Log\LoggerInterface;
use Symfony\Component\HttpFoundation\Response;

final class UserController
{
    public function __construct(
        private readonly LoggerInterface $logger,
    ) {}

    public function show(string $userId): Response
    {
        $this->logger->info('User {userId} logged in.', ['userId' => $userId]);

        return new Response();
    }
}
```

```yaml
# config/packages/prod/monolog.yaml
monolog:
    handlers:
        file:
            type: stream
            level: error
            path: '%kernel.logs_dir%/%kernel.environment%.log'
            formatter: 'monolog.formatter.json'
```

## Console commands (Symfony)

For universal CLI rules, see `references/cli-applications.md`. This section owns only Symfony Console APIs and conventions.

- Register commands with `#[AsCommand]` and return `Command::SUCCESS` (0), `Command::FAILURE` (1), or `Command::INVALID` (2).
- On Symfony 6.4, extend `Command` and implement `execute(InputInterface $input, OutputInterface $output): int`. Symfony 7.3 and newer also support invokable command classes with `__invoke(): int` and the `#[Argument]` and `#[Option]` parameter attributes.
- Implement `SignalableCommandInterface` for command signal handling, or listen to `ConsoleEvents::SIGNAL`. Follow `references/portability.md` for `pcntl` availability. Use the `handleSignal()` signature declared by the active Symfony version; Symfony 6.4 differs from 7.4 and newer.

```php
<?php

declare(strict_types=1);

namespace App\Command;

use Symfony\Component\Console\Attribute\AsCommand;
use Symfony\Component\Console\Command\Command;
use Symfony\Component\Console\Input\InputArgument;
use Symfony\Component\Console\Input\InputInterface;
use Symfony\Component\Console\Output\ConsoleOutputInterface;
use Symfony\Component\Console\Output\OutputInterface;

#[AsCommand(name: 'app:export-orders', description: 'Export orders to a CSV file')]
final class ExportOrdersCommand extends Command
{
    protected function configure(): void
    {
        $this->addArgument('path', InputArgument::REQUIRED, 'Destination path');
    }

    protected function execute(InputInterface $input, OutputInterface $output): int
    {
        $path = $input->getArgument('path');
        if (!is_string($path) || $path === '') {
            $errorOutput = $output instanceof ConsoleOutputInterface ? $output->getErrorOutput() : $output;
            $errorOutput->writeln('<error>A destination path is required.</error>');

            return Command::INVALID;
        }

        $output->writeln("Exported to {$path}.");

        return Command::SUCCESS;
    }
}
```

## Toolchain (Symfony)

```bash
composer require --dev phpstan/phpstan phpstan/phpstan-symfony
composer require --dev friendsofphp/php-cs-fixer
composer require --dev phpunit/phpunit symfony/test-pack
```

For PHP CS Fixer configuration and the formatting standard, see `references/toolchain.md` and `references/style.md`.

For the base PHPStan configuration (`level`, `phpVersion`, `paths`, and the deprecation rules include), see `references/toolchain.md`. Add these Symfony-specific settings to `phpstan.neon`:

```neon
includes:
    - vendor/phpstan/phpstan-symfony/extension.neon
    - vendor/phpstan/phpstan-symfony/rules.neon
parameters:
    symfony:
        containerXmlPath: var/cache/dev/App_KernelDevDebugContainer.xml
```

If the project uses PHP config files, add `scanDirectories: [var/cache/dev/Symfony/Config]` and `scanFiles: [vendor/symfony/dependency-injection/Loader/Configurator/ContainerConfigurator.php]` to `parameters`.

## Testing (Symfony)

Follow `references/testing.md` for universal test structure and test isolation rules.

```php
// Unit test: no framework needed
final class UserServiceTest extends TestCase
{
    public function testItThrowsWhenUserNotFound(): void
    {
        $repo = $this->createMock(UserRepositoryInterface::class);
        $repo->method('find')->willReturn(null);

        $service = new UserService($repo);

        $this->expectException(UserNotFoundException::class);
        $service->findOrFail(99);
    }
}

// Functional test: full Symfony kernel
final class UserControllerTest extends WebTestCase
{
    public function testShowReturns404ForUnknownUser(): void
    {
        $client = static::createClient();
        $client->request('GET', '/users/99999');
        $this->assertResponseStatusCodeSame(404);
    }
}
```

- Use `KernelTestCase` for integration tests (services, repositories).
- Use `WebTestCase` for HTTP layer tests.
- Use `dama/doctrine-test-bundle` to wrap each test in a database transaction and roll it back.
- Use `doctrine/doctrine-fixtures-bundle` to load fixture data.
- Test console commands with `CommandTester` and console applications with `ApplicationTester`; call `setAutoExit(false)` before passing an application to `ApplicationTester`. Follow `references/cli-applications.md` for command entrypoints and exit codes.

## Security (Symfony-specific)

Follow `references/security.md` for universal security rules. The items below add Symfony API specifics.

- CSRF: enabled in forms automatically. For API endpoints, use API tokens or `lexik/jwt-authentication-bundle`.
- Twig auto-escaping: `.html.twig` templates escape output by default. Never use `|raw` for untrusted content.
- Never use `$_GET`, `$_POST`, `$_SESSION` directly; use the `Request` object and session service.
- Secrets: use the Symfony Secrets vault (`bin/console secrets:set`) or environment variables. Never commit secrets; exclude `.env` in `.gitignore`.
- Security headers: set the required security headers in a `kernel.response` event listener or at the web server. SecurityBundle handles authentication and authorization, not these headers.
