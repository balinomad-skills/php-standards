# Types

For PHP feature minimum versions and eligibility, see `references/versions.md`.

## strict_types declaration

Every PHP file MUST begin with `declare(strict_types=1)`. Without it, PHP silently coerces types (e.g. the string `"5"` becomes the integer `5`), masking bugs.

```php
<?php

declare(strict_types=1);
```

## Type declarations

All class, function, and method signatures MUST carry type declarations.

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

Use `void` when a method intentionally returns nothing. Use `never` (PHP 8.1+) when a function always throws or always exits (`die`, `exit`):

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
public ?string $email = null;
```

In a union, `null` MUST be last:

```php
public string|int|null $value = null;
```

## Union types

```php
function format(int|float $number): string { ... }
function render(string|Stringable $content): string { ... }
```

Do not use unions as a substitute for proper polymorphism. If you have more than three types in a union, consider introducing an abstraction.

## Standalone true, false, and null types (PHP 8.2+)

PHP 8.2 allows `true`, `false`, and `null` as standalone types. Use them only when the contract is exactly one of those values. On PHP 8.1 override projects, use `bool` for `true` or `false`, or a nullable type where the contract allows a value.

```php
<?php

declare(strict_types=1);

function alwaysTrue(): true
{
    return true;
}

function alwaysFalse(): false
{
    return false;
}

function alwaysNull(): null
{
    return null;
}
```

## Intersection types (PHP 8.1+)

The value must satisfy _all_ types simultaneously. Useful for generic-style constraints:

```php
function paginate(Countable&Traversable $collection): array { ... }
```

## DNF (Disjunctive Normal Form) types (PHP 8.2+)

Combinations of unions and intersections. Intersections are parenthesized; each union segment goes on its own line when split. For PHP 8.1 overrides, use a union or intersection type without DNF:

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
- `never`: function never returns (always throws or exits). Required for total-abort helpers. Available in PHP 8.1 and later.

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

A readonly property can be initialized once, normally in the constructor, and cannot be modified afterward. Use for DTOs, value objects, and domain events:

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

On PHP 8.3 and later, a readonly property can be reinitialized during `__clone()` by direct assignment. On PHP 8.1 and 8.2, assigning a readonly property during cloning throws `Error`; return a new instance instead. On PHP 8.4 and later, indirect modification by reference in `__clone()` is not allowed:

```php
class MutablePoint
{
    public readonly int $x;

    public function __construct(int $x)
    {
        $this->x = $x;
    }

    public function __clone()
    {
        $this->x = 0;
    }
}
```

On PHP 8.6 and later, a readonly property may declare a default value. The default value initializes the property, so the property cannot be assigned again, even in the constructor. A default on a promoted constructor parameter is a parameter default, not a property default. On PHP 8.5 and earlier, declare the property without a default and initialize it in the constructor:

```php
class Config
{
    public readonly int $timeout = 30;
}

class PromotedConfig
{
    public function __construct(public readonly int $timeout = 30) {}
}
```

## Readonly classes (PHP 8.2+)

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

On PHP 8.3 and later, anonymous classes may also be declared `readonly`. On PHP 8.2, `readonly` is not allowed on an anonymous class; on PHP 8.1 override projects, use `readonly` properties on a named class:

```php
$money = new readonly class (100) {
    public function __construct(public int $amount) {}
};
```

## Asymmetric visibility (PHP 8.4+)

Control read and write access independently:

```php
class Product
{
    public private(set) int $id;        // public read, private write
    public protected(set) float $price; // public read, protected write
}
```

Use for domain entities where reads should be public but writes should be controlled by the class or its subclasses.

On PHP 8.4 and later, asymmetric visibility applies only to typed properties. The set visibility must be the same as or more restrictive than the get visibility; `protected public(set)` is a syntax error. A `private(set)` property is automatically final and cannot be redeclared in a child class. Do not put spaces in the modifier: `private(set)`, not `private( set )`. On PHP 8.3 and earlier, including PHP 8.1 and 8.2 override projects, use a private or protected property with a getter method or constructor initialization, such as `private int $id; public function id(): int { return $this->id; }`.

On PHP 8.5 and later, static properties may use asymmetric visibility. On PHP 8.4 and earlier, static asymmetric visibility is a fatal error; use a private static property with a static accessor instead:

```php
class Manager
{
    public private(set) static int $calls = 0;

    public static function record(): void
    {
        self::$calls++;
    }
}
```

## Property hooks (PHP 8.4+)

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

On PHP 8.4 and later, property hooks are incompatible with `readonly` properties; declaring both is a fatal error. On PHP 8.3 and earlier, including PHP 8.1 and 8.2 override projects, hook syntax is a parse error; use explicit getters/setters or constructor initialization instead.

## Cloning with property overrides (PHP 8.5+)

On PHP 8.5 and later, `clone($object, ['property' => $value])` returns a copy with listed properties overridden. Overrides run after `__clone()` and honor property visibility. Use it for immutable copy-with methods, including readonly properties. Plain `clone $object` remains valid when no overrides are needed. On PHP 8.4 and earlier, construct a new instance with the changed values:

```php
class Point
{
    public function __construct(
        public readonly int $x,
        public readonly int $y,
    ) {}

    public function withX(int $x): static
    {
        return clone($this, ['x' => $x]);
    }
}
```

## Final promoted properties (PHP 8.5+)

On PHP 8.5 and later, constructor property promotion may be used for a final property. On PHP 8.4 and earlier, declare the final property separately and assign it in the constructor:

```php
class Order
{
    public function __construct(final public int $id) {}
}
```

```php
class Order
{
    final public int $id;

    public function __construct(int $id)
    {
        $this->id = $id;
    }
}
```

## Type coercion pitfalls

| Expression                     | Without strict_types | With strict_types                       |
| ------------------------------ | -------------------- | --------------------------------------- |
| `fn(int $n)` called with `"5"` | `$n === 5` (coerced) | TypeError                               |
| `fn(float $n)` called with `5` | `$n === 5.0`         | `$n === 5.0` (int accepted and widened) |
| `"0" == false`                 | `true`               | `true` (operator issue, not type)       |

Use `===` instead of `==` unless type coercion is intentional and documented. Strict types do not affect comparison operators.

On PHP 8.5 and later, casting a float that cannot be represented as an int, such as `(int) 1e20`, or casting `NAN` to another type emits a warning. Validate ranges and avoid lossy casts instead of using casts as validation.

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
