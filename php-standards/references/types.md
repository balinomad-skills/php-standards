# Types

## Version baseline

The default PHP baseline is **8.3**. The skill supports PHP 8.3 through 8.6.

Projects that declare PHP 8.1 or 8.2 receive an end-of-life warning. Use only syntax compatible with the declared version. Projects that declare PHP 8.0 or earlier are unsupported. The session-start protocol stops code generation for those projects.

Features are tagged with their minimum version. This table is not exhaustive.

| Feature                                                                                                                                                                                                                                                  | Minimum version            |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------- |
| Enums, readonly properties, intersection types, `never`                                                                                                                                                                                                  | **8.1** (override only)    |
| Readonly classes, DNF types, `true`/`false`/`null` standalone types                                                                                                                                                                                      | **8.2** (override only)    |
| Typed class constants                                                                                                                                                                                                                                    | **8.3** (default baseline) |
| Property hooks, asymmetric visibility, `new` without parentheses                                                                                                                                                                                         | **8.4**                    |
| Pipe operator `\|>`, closures in constant expressions, `#[\NoDiscard]`, attributes on constants, `#[\Override]` on properties, static asymmetric visibility, promoted final properties, `clone()` with properties                                        | **8.5**                    |
| Default values for readonly properties, reference assignment on `WeakMap`, `__debugInfo()` on enums, `#[\Override]` on class constants, partial function application, mutating objects stored in constants, endianness modifiers for `pack()`/`unpack()` | **8.6**                    |

When writing code, stay within the PHP version detected in the session-start protocol. When a higher-version feature would meaningfully improve the code, show it in a separate block annotated with the required version.

## strict_types declaration

Every PHP file MUST begin with `declare(strict_types=1)`. Without it, PHP silently coerces types (e.g. the string `"5"` becomes the integer `5`), masking bugs.

```php
<?php

declare(strict_types=1);
```

## Scalar types

| PHP type | Keyword  | Notes                  |
| -------- | -------- | ---------------------- |
| Integer  | `int`    | not `integer`          |
| Float    | `float`  | not `double` or `real` |
| String   | `string` |                        |
| Boolean  | `bool`   | not `boolean`          |

## Return types: always declare them

```php
// GOOD: explicit return type
public function findById(int $id): ?User { ... }

// BAD: implicit mixed return
public function findById($id) { ... }
```

Use `void` when a method intentionally returns nothing. Use `never` when a function always throws or always exits (`die`, `exit`):

```php
public function delete(int $id): void { ... }

public function abort(string $message, int $code = 500): never
{
    http_response_code($code);
    exit(json_encode(['error' => $message]));
}
```

## Nullable types

Use the `?T` shorthand when a type is `T|null`:

```php
public function findByEmail(?string $email): ?User { ... }
```

In a union, `null` MUST be last:

```php
function process(string|int|null $value): string|null { ... }
```

## Union types (PHP 8.0+)

```php
function format(int|float $number): string { ... }
function render(string|Stringable $content): string { ... }
```

Do not use unions as a substitute for proper polymorphism. If you have more than three types in a union, consider introducing an abstraction.

## Intersection types (PHP 8.1+)

The value must satisfy _all_ types simultaneously. Useful for generic-style constraints:

```php
function paginate(Countable&Traversable $collection): array { ... }
```

## DNF (Disjunctive Normal Form) types (PHP 8.2+)

Combinations of unions and intersections. Intersections are parenthesized; each union segment goes on its own line when split:

```php
function handle((Stringable&Countable)|array|null $input): void { ... }

function complex(
    (Countable&Traversable)
    |(ArrayAccess&Countable)
    |null $data
): void { ... }
```

## mixed and never

- `mixed`: accepts any type. Avoid; prefer specific types or unions.
- `never`: function never returns (always throws or exits). Required for total-abort helpers.

## Enums (PHP 8.1+)

Prefer backed enums for anything stored in a database or serialized:

```php
enum Status: string
{
    case Pending   = 'pending';
    case Active    = 'active';
    case Suspended = 'suspended';

    public static function fromLabel(string $label): self
    {
        return match ($label) {
            'Pending'   => self::Pending,
            'Active'    => self::Active,
            'Suspended' => self::Suspended,
            default     => throw new ValueError("Unknown status: $label"),
        };
    }
}
```

Use enums instead of class constants for finite sets of named values. Enums are type-safe, self-documenting, and support methods.

Pure enums (no backing type) for cases not stored externally:

```php
enum Direction
{
    case North;
    case South;
    case East;
    case West;
}
```

## Readonly properties (PHP 8.1+)

A readonly property can only be initialized once, in the constructor. Use for DTOs, value objects, and domain events:

```php
class OrderCreated
{
    public function __construct(
        public readonly int $orderId,
        public readonly string $customerId,
        public readonly \DateTimeImmutable $occurredAt,
    ) {}
}
```

## Readonly classes (PHP 8.2+; not available in 8.1)

`readonly class` makes every property implicitly readonly. Prefer over annotating each property individually when all properties are readonly:

```php
readonly class Money
{
    public function __construct(
        public int $amount,
        public string $currency,
    ) {}

    public function add(Money $other): self
    {
        if ($this->currency !== $other->currency) {
            throw new \InvalidArgumentException('Currency mismatch');
        }
        return new self($this->amount + $other->amount, $this->currency);
    }
}
```

## Asymmetric visibility (PHP 8.4+; not available in 8.1–8.3)

Control read and write access independently:

```php
class Product
{
    public private(set) int $id;        // public read, private write
    public protected(set) float $price; // public read, protected write
}
```

Use for domain entities where reads should be public but writes should be controlled by the class or its subclasses.

## Property hooks (PHP 8.4+; not available in 8.1–8.3)

Add get/set logic directly on a property instead of a separate method:

```php
class User
{
    public string $email {
        set {
            if (!filter_var($value, FILTER_VALIDATE_EMAIL)) {
                throw new \InvalidArgumentException("Invalid email: $value");
            }
            $this->email = strtolower($value);
        }
    }

    public string $displayName {
        get => "{$this->firstName} {$this->lastName}";
    }
}
```

Use property hooks instead of explicit getters/setters when the logic is simple and the property is meaningful to external callers.

## Type coercion pitfalls

| Expression                     | Without strict_types | With strict_types                       |
| ------------------------------ | -------------------- | --------------------------------------- |
| `fn(int $n)` called with `"5"` | `$n === 5` (coerced) | TypeError                               |
| `fn(float $n)` called with `5` | `$n === 5.0`         | `$n === 5.0` (int accepted and widened) |
| `"0" == false`                 | `true`               | `true` (operator issue, not type)       |

Use `===` instead of `==` unless type coercion is intentional and documented (see `SKILL.md`). Strict types do not affect comparison operators.

## PHPDoc types vs. native types

Prefer native PHP type declarations over PHPDoc annotations. Add PHPDoc only when the native type system cannot express the constraint. See `references/phpdoc.md` for the full tag catalog, array shape syntax, generics (`@template`, `@extends`), and PHPStan/Psalm type extensions.

Quick rule:

```php
// GOOD: native types sufficient; no PHPDoc needed
public function findById(int $id): ?User { ... }

// GOOD: PHPDoc adds what native types cannot: the list shape and element type
/**
 * @return list<User>
 */
public function findAll(): array { ... }

// BAD: PHPDoc duplicates what the signature already says
/**
 * @param int $id
 * @return User|null
 */
public function findById(int $id): ?User { ... }
```
