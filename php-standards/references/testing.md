# Testing

For CLI command entrypoints, exit codes, standard streams, and testable command structure, see `references/cli-applications.md`.

## Framework: PHPUnit

PHPUnit is the de-facto standard. Require it in `require-dev`:

```bash
composer require --dev phpunit/phpunit
```

Minimum `phpunit.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<phpunit xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:noNamespaceSchemaLocation="vendor/phpunit/phpunit/phpunit.xsd"
         bootstrap="vendor/autoload.php"
         colors="true"
         cacheDirectory=".phpunit.cache">
    <testsuites>
        <testsuite name="Unit">
            <directory>tests/Unit</directory>
        </testsuite>
        <testsuite name="Integration">
            <directory>tests/Integration</directory>
        </testsuite>
        <testsuite name="Feature">
            <directory>tests/Feature</directory>
        </testsuite>
    </testsuites>
    <source>
        <include>
            <directory>src</directory>
        </include>
    </source>
</phpunit>
```

Treat deprecations as test failures. `PHPUnit 12.5` supports `--fail-on-deprecation`; verify the option for the PHPUnit release allowed by the project's declared PHP version, and see the compatibility table in `references/toolchain.md` for runner PHP requirements. When the PHPUnit release does not support the option, configure equivalent deprecation handling in `phpunit.xml`. For the CI command gate, see `references/ci.md`.

## Test structure: Arrange / Act / Assert

Every test follows the AAA pattern:

```php
final class MoneyTest extends TestCase
{
    public function testItAddsAmountsOfTheSameCurrency(): void
    {
        // Arrange
        $five  = new Money(500, 'GBP');
        $three = new Money(300, 'GBP');

        // Act
        $result = $five->add($three);

        // Assert
        $this->assertSame(800, $result->amount);
        $this->assertSame('GBP', $result->currency);
    }
}
```

- Test classes MUST be `final` unless subclassing is intentional.
- Test methods MUST have `void` return type.
- One concept per test. Split tests that assert unrelated things.

## Naming

Suffix test classes with `Test` and mirror the class-under-test path:

```text
src/Services/PaymentService.php   → tests/Services/PaymentServiceTest.php
src/Domain/User/User.php          → tests/Domain/User/UserTest.php
```

Test methods use the `test` prefix or the `#[Test]` attribute. Names describe the behavior, not the implementation. PHP methods are camelCase by convention, so the camelCase `testIt…` form is the **default** because it is consistent with the rest of the codebase:

```php
// DEFAULT: camelCase; consistent with PHP's method naming convention
public function testItThrowsWhenCurrencyDiffers(): void { ... }
```

The snake_case form with the `#[Test]` attribute is also valid:

```php
use PHPUnit\Framework\Attributes\Test;

#[Test]
public function it_throws_when_currency_differs(): void { ... }
```

**Consistency rule**: scan the existing test files before writing new tests.

- If the repo uses camelCase consistently → use camelCase.
- If the repo uses snake_case consistently → use snake_case.
- If the repo uses both, or has no existing tests → default to camelCase.
- Never mix both styles within a single test class.

## Test doubles

Use PHPUnit's built-in mock builder for simple cases:

```php
$mailer = $this->createMock(MailerInterface::class);
$mailer->expects($this->once())
       ->method('send')
       ->with($this->callback(fn(object $msg): bool => $msg->to === 'a@b.com'));
```

For complex or multi-test scenarios, use **Mockery** (recommended):

```bash
composer require --dev mockery/mockery
```

```php
$mailer = Mockery::mock(MailerInterface::class);
$mailer->shouldReceive('send')
       ->once()
       ->with(Mockery::on(fn(object $msg): bool => $msg->to === 'a@b.com'));
```

Rules:

- Mock only what you own (interfaces/contracts you control).
- Do not mock third-party concrete classes directly; wrap them behind an interface first.
- Prefer stubs (return values) over mocks (verify calls) when possible. Stubs are less brittle.
- Verify only interactions relevant to the behavior under test. Do not add expectations for unrelated calls.

```php
// BAD: asserts an unrelated logger call
$logger = $this->createMock(LoggerInterface::class);
$logger->expects($this->once())->method('info');

// GOOD: asserts only the repository call that defines the behavior
$repository = $this->createMock(OrderRepository::class);
$repository->expects($this->once())
    ->method('save')
    ->with($this->callback(fn(Order $order): bool => $order->isCancelled()));
```

## Data providers

Use data providers to run the same assertion logic over multiple inputs:

```php
use PHPUnit\Framework\Attributes\DataProvider;

#[DataProvider('invalidEmailProvider')]
public function testItRejectsInvalidEmails(string $email): void
{
    $this->expectException(\InvalidArgumentException::class);
    new User(email: $email);
}

public static function invalidEmailProvider(): array
{
    return [
        'empty'          => [''],
        'no at sign'     => ['notanemail'],
        'no domain'      => ['user@'],
        'multiple ats'   => ['a@@b.com'],
    ];
}
```

Data provider methods MUST be `public static`.

## Assertions

Use the most specific assertion available:

| Situation                         | Preferred assertion                    |
| --------------------------------- | -------------------------------------- |
| Value equality with type check    | `assertSame($expected, $actual)`       |
| Value equality without type check | `assertEquals($expected, $actual)`     |
| Instance of a class               | `assertInstanceOf(Foo::class, $obj)`   |
| Array contains item               | `assertContains($item, $array)`        |
| Array has key                     | `assertArrayHasKey('key', $arr)`       |
| Exception thrown                  | `expectException(FooException::class)` |
| Exception message                 | `expectExceptionMessage('…')`          |
| Count                             | `assertCount(3, $collection)`          |

Prefer `assertSame` over `assertEquals` to catch type coercion bugs.

## Testing exceptions

```php
public function testItThrowsOnNegativeAmount(): void
{
    $this->expectException(\InvalidArgumentException::class);
    $this->expectExceptionMessage('Amount must be positive');

    new Money(-1, 'USD');
}
```

## Integration tests

Test database interactions against a real (test) database. Use transactions to roll back after each test:

```php
abstract class DatabaseTestCase extends TestCase
{
    protected \PDO $pdo;

    protected function setUp(): void
    {
        $this->pdo = TestDatabase::connection();
        $this->pdo->beginTransaction();
    }

    protected function tearDown(): void
    {
        $this->pdo->rollBack();
    }
}
```

For framework-specific test traits and helpers, see the active framework file.

## Coverage

Aim for ≥ 80% line coverage on domain and application layers. Coverage is a diagnostic, not a goal: 100% coverage with meaningless assertions is worse than 70% with meaningful ones.

Every new public method and significant logic path MUST have tests with meaningful assertions. The coverage target does not replace this requirement.

Generate a coverage report:

```bash
XDEBUG_MODE=coverage vendor/bin/phpunit --coverage-html build/coverage
```

Coverage requires Xdebug or PCOV loaded in the PHP CLI. See `references/toolchain.md` for coverage-driver selection, installation, and behavior, and `references/ci.md` for the CI coverage setup with `shivammathur/setup-php`.

## Test isolation

- Each test must be independent: no shared mutable state between tests.
- Do not rely on test execution order.
- Clean up side effects (files, DB rows, global state) in `tearDown()`.

## Testing with Pest (alternative runner)

[Pest](https://pestphp.com/) provides an expressive DSL on top of PHPUnit:

```php
it('adds amounts of the same currency', function (): void {
    $result = (new Money(500, 'GBP'))->add(new Money(300, 'GBP'));

    expect($result->amount)->toBe(800)
        ->and($result->currency)->toBe('GBP');
});
```

Pest is fully compatible with PHPUnit assertions and runs in the same way.

For Pest PHP compatibility, see the compatibility table in `references/toolchain.md`.
