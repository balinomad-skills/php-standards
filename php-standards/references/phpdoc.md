# PHPDoc

Sources: PSR-5 (PHPDoc format), PSR-19 (PHPDoc tags), PHPStan type system, Psalm annotations. PHPStan and Psalm understand the same core syntax; prefixed variants (`@phpstan-*`, `@psalm-*`) exist only as escape hatches when a tool would reject a tag the other doesn't understand.

## When to write a DocBlock

Write a DocBlock when the signature alone is insufficient:

Illustrative example; not executable.

```php
// OMIT: signature is self-documenting
public function isActive(): bool { ... }
public function __construct(private readonly int $id) {}

// WRITE: PHPDoc adds essential information the signature cannot express
/**
 * Returns all users matching the filter, ordered by name ascending.
 *
 * @param array<string, mixed> $filters Key-value pairs of column constraints.
 * @return list<User>                   Always a list (sequential, 0-indexed).
 * @throws DatabaseException            On connection or query failure.
 */
public function findByFilters(array $filters): array { ... }
```

Never write a DocBlock that duplicates what native types already express:

Illustrative example; not executable.

```php
// BAD: pure noise; adds nothing over the signature
/**
 * @param int $id
 * @return User|null
 */
public function find(int $id): ?User { ... }

// GOOD: remove it; the signature is complete
public function find(int $id): ?User { ... }
```

## DocBlock structure

Illustrative example; not executable.

```php
/**
 * Summary: one sentence, ending with a period.         ← use when a summary is present
 *                                                       ← blank line after the summary
 *
 * Extended description: multiple sentences or          ← optional; explains WHY,
 * paragraphs explaining context, constraints,          ← not WHAT (the code shows that)
 * edge cases, or usage examples.
 *
 * @param  Type   $name  Description.                   ← tags after the blank line
 * @param  Type   $name2 Description.
 * @return Type          Description (if not obvious).
 * @throws ExceptionType When condition.
 */
```

Rules:

- A DocBlock MAY contain tags only. Tag-only DocBlocks are valid, for example `/** @api */`, `/** @var Type $name */`, `/** @deprecated 2.4.0 Use Replacement::method(). */`, and `/** @use HasFactory<User> */`.
- When a DocBlock contains a summary, the summary MUST be a single line ending with a period. This is a skill convention.
- When a DocBlock contains a summary and a description, a blank line separates the summary from the description.
- When a DocBlock contains a summary or description, a blank line separates the summary or description from the tags.
- When a DocBlock contains a summary or description, tags MUST follow the blank line. Never inline tags with the description.
- Descriptions in tags are optional when the tag type is self-explanatory.

## Tag ordering

Tags appear in this order, omitting sections that are not applicable:

1. Generics (`@template`, `@extends`, `@implements`, `@use`): before all other tags. `@template` applies to classes, functions, and methods. Place `@use` above the `use` statement inside the class body, not in the class DocBlock.
2. `@param` (one per parameter, in signature order)
3. `@return`
4. `@throws` (one per exception type)
5. `@var` (properties; not mixed with method tags)
6. `@deprecated`
7. `@internal` / `@api`
8. `@see` / `@link`
9. `@since` / `@version`

## Core tags

### @param

Illustrative example; not executable.

```php
/**
 * @param string          $email   Email address to validate.
 * @param positive-int    $retries Maximum number of retry attempts.
 * @param array<int, Tag> $tags    Indexed list of tags.
 */
public function send(string $email, int $retries, array $tags): void { ... }
```

- One `@param` per parameter, in declaration order.
- Required when the native type is too broad (`array`, `object`, `mixed`, `callable`) and the actual shape matters.
- Optional when the parameter type is a concrete class and no further detail is needed.
- Format: `@param Type $name Description.`; type before `$name`.

### @return

Illustrative example; not executable.

```php
/** @return list<User> Always 0-indexed; empty array when no results. */

/** @return array{id: int, name: string} Exact shape guaranteed. */

/** @return never Used in declarations only; signals that the function always throws or exits. */
```

- Required when the return type is `array`, `mixed`, or `object` and the actual shape is meaningful.
- Required when `@return static`, `@return self`, or `@return $this` is more precise than the native return type.
- Omit when the native return type already conveys everything.

### @throws

Illustrative example; not executable.

```php
/**
 * @throws UserNotFoundException  When no user matches the given id.
 * @throws DatabaseException      On connection or query failure.
 */
public function findOrFail(int $id): User { ... }
```

- One `@throws` per distinct exception type.
- Document only exceptions that callers are expected to handle. Do not document exceptions from programming errors (e.g. `LogicException`) unless the caller genuinely needs to catch them.
- PHPStan does not require `@throws`. Psalm reports missing `@throws` tags only when `checkForThrowsDocblock` is enabled. When enabled, Psalm requires a `@throws` tag for every thrown exception, including programming errors. Document those exceptions or disable the setting.

### @var

Used on class properties and local variables when the native type is too broad:

Illustrative example; not executable.

```php
class ProductRepository
{
    /** @var array<int, Product> */
    private array $cache = [];

    /** @var non-empty-string */
    private string $tableName;
}
```

For local variables in method bodies (use sparingly):

Illustrative example; not executable.

```php
/**
 * @return list<array{id: int, name: string}>
 */
public function parse(string $json): array
{
    /** @var array{items: list<array{id: int, name: string}>} $data */
    $data = json_decode($json, true, 512, JSON_THROW_ON_ERROR);
    return $data['items'];
}
```

### @deprecated

Illustrative example; not executable.

```php
/**
 * @deprecated 2.4.0 Use UserService::createFromDto() instead.
 */
public function createUser(string $name, string $email): User { ... }
```

Format: `@deprecated <version> <replacement or reason>.` PHPStan core does not report usages of `@deprecated` symbols. The `phpstan-deprecation-rules` extension is required to report those usages. When installed, the extension reports them at every level, including level 0. The recommended toolchain in `toolchain.md` installs this extension.

### @internal

Marks a symbol as implementation detail, not part of the public API. PHPStan reports internal usages only when `bleedingEdge` is enabled (PHPStan 2.1.13+ Bleeding Edge). PHPStan checks the top-level namespace, not the package. Psalm reports internal usage by default.

Illustrative example; not executable.

```php
/**
 * @internal Use PaymentFacade::charge() instead.
 */
final class StripeHttpClient { ... }
```

### @api

Explicitly marks a symbol as public API, useful when `@internal` is applied to the surrounding class but one method is intentionally public:

Illustrative example; not executable.

```php
/** @api */
public function getVersion(): string { ... }
```

### @inheritDoc

Signals that the DocBlock is intentionally inherited from the parent:

Illustrative example; not executable.

```php
interface Repository
{
    /**
     * Finds an entity by its identifier.
     *
     * @throws EntityNotFoundException When no entity matches the id.
     */
    public function findById(int $id): object;
}

class DoctrineUserRepository implements Repository
{
    /** @inheritDoc */
    public function findById(int $id): object
    {
        // implementation
    }
}
```

Use `{@inheritDoc}` (inline form) when you want to _augment_ the parent description. Use `@inheritDoc` (tag form) when the entire DocBlock is inherited. Omitting the DocBlock entirely is equivalent to `@inheritDoc`; PHPDoc inheritance is implicit.

### @method

Documents magic `__call` methods on a class, enabling IDE and PHPStan support:

Illustrative example; not executable.

```php
/**
 * @method static User         find(int $id)
 * @method static list<User>   where(string $column, mixed $value)
 * @method static User         create(array<string, mixed> $attributes)
 */
class User extends Model { ... }
```

### @property / @property-read / @property-write

Documents magic properties accessed via `__get` / `__set`:

Illustrative example; not executable.

```php
/**
 * @property      string $name    Mutable full name.
 * @property-read int    $id      Read-only identifier.
 * @property-write string $email  Write-only for privacy.
 */
class User extends Model { ... }
```

### @see / @link

Cross-reference to related code or external documentation:

Illustrative example; not executable.

```php
/**
 * @see UserRepository::findById()  For the database-backed implementation.
 * @see https://tools.ietf.org/html/rfc5321  Email address specification.
 */
```

## PHPStan / Psalm type extensions

These annotations extend the native type system. Prefer the unprefixed form; both PHPStan and Psalm understand it. Use `@phpstan-*` or `@psalm-*` prefixes only when a tool or IDE in the pipeline does not understand advanced syntax. phpDocumentor 3.0 and later understand generics and generic-like array syntax.

### Array types

Illustrative example; not executable.

```php
// Generic indexed array: key type, value type
/** @param array<string, User> $userMap */

// List: sequential 0-indexed array (never string keys)
/** @return list<Product> */

// Non-empty variants
/** @return non-empty-list<string> */
/** @param non-empty-array<string, int> $scores */

// Array shape: exact key-value structure
/** @return array{id: int, name: string, email: string} */
/** @param array{0: string, 1?: int} $pair */  // ? = optional key

// Tuple: positional shape
/** @return array{string, int, bool} */
```

Use `list<T>` over `array<int, T>` when you want to signal that the array is always sequential (no gaps, starts at 0). PHPStan enforces this distinction.

### Generics with @template

Illustrative example; not executable.

```php
/**
 * @template T
 */
class Collection
{
    /** @var list<T> */
    private array $items = [];

    /** @param T $item */
    public function add(mixed $item): void
    {
        $this->items[] = $item;
    }

    /** @return T|null */
    public function first(): mixed
    {
        return $this->items[0] ?? null;
    }
}

// Usage: PHPStan infers T = User
/** @var Collection<User> $users */
$users = new Collection();
$users->add(new User(1, 'Alice'));
```

### @template constraints

Constrain the type parameter to a supertype:

Illustrative example; not executable.

```php
/**
 * @template T of \Throwable
 * @param T $exception
 * @return T
 */
function wrapAndRethrow(\Throwable $exception): \Throwable { ... }
```

### @extends, @implements, @use

Required when a class/interface extends or implements a generic type:

Illustrative example; not executable.

```php
/**
 * @template T
 * @extends AbstractRepository<T>
 * @implements RepositoryInterface<T>
 */
class DoctrineRepository extends AbstractRepository implements RepositoryInterface
{
    // T is resolved at the call site
}

// Concrete subclass: pin the type
/**
 * @extends DoctrineRepository<User>
 */
class DoctrineUserRepository extends DoctrineRepository { ... }

// Generic trait
/**
 * @template T
 */
trait HasFactory
{
    /** @return T */
    abstract public function make(): mixed;
}

class UserFactory
{
    /** @use HasFactory<User> */
    use HasFactory;
}
```

### Type aliases with @phpstan-type

Define a reusable type alias in a class DocBlock. PHPStan requires the class-level form and reports `class.notFound` for a file-level alias. Psalm also accepts a file-level alias.

Illustrative example; not executable.

```php
/**
 * @phpstan-type UserId positive-int
 * @phpstan-type UserRecord array{id: UserId, name: non-empty-string, email: string}
 */
class UserMapper
{
    /** @return UserRecord */
    public function toRecord(User $user): array { ... }
}
```

Import a type alias defined elsewhere with `@phpstan-import-type`:

Illustrative example; not executable.

```php
/**
 * @phpstan-import-type UserRecord from UserMapper
 */
class UserRepository
{
    /** @return list<UserRecord> */
    public function findAll(): array { ... }
}
```

### Special scalar types

| Type               | Meaning                                                                       |
| ------------------ | ----------------------------------------------------------------------------- |
| `positive-int`     | Integer ≥ 1                                                                   |
| `non-negative-int` | Integer ≥ 0                                                                   |
| `negative-int`     | Integer ≤ -1                                                                  |
| `non-zero-int`     | Integer ≠ 0 (PHPStan only)                                                    |
| `non-empty-string` | String with length ≥ 1                                                        |
| `numeric-string`   | String that is also numeric                                                   |
| `class-string`     | Any fully-qualified class name string                                         |
| `class-string<T>`  | FQCN of a class that is or extends T                                          |
| `interface-string` | Interface name string (PHPStan: `class-string` alias; Psalm: interfaces only) |
| `callable-string`  | String that is callable                                                       |
| `array-key`        | `int\|string`                                                                 |
| `scalar`           | `int\|float\|string\|bool`                                                    |
| `object`           | Any object                                                                    |
| `never`            | Type of a function that never returns                                         |
| `mixed`            | Any type (avoid; prefer specific unions)                                      |
| `$this`            | The exact calling instance (fluent builders)                                  |
| `static`           | Late-static-bound class                                                       |

PHPStan treats `interface-string` as an alias for `class-string` and accepts `stdClass::class`. Psalm restricts `interface-string` to interfaces and rejects `stdClass::class`. Psalm rejects `non-zero-int` as an unrecognized type.

### Callable and Closure types

Illustrative example; not executable.

```php
// Generic callable (any callable)
/** @param callable $fn */

// Typed closure: preferred; explicit signature
/** @param \Closure(User): bool $predicate */
/** @param \Closure(string, int): void $handler */

// Callable with signature (PHPStan syntax)
/** @param callable(string $key, mixed $value): bool $filter */
```

Higher-order function example:

```php
/**
 * @template TIn
 * @template TOut
 * @param list<TIn>            $items
 * @param \Closure(TIn): TOut  $fn
 * @return list<TOut>
 */
function map(array $items, \Closure $fn): array
{
    return array_map($fn, $items);
}
```

### Purity annotations

Illustrative example; not executable.

```php
/**
 * @phpstan-pure
 *
 * This function has no side effects and always returns the same output
 * for the same input. PHPStan can use this for deeper analysis.
 */
function formatCurrency(int $cents, string $currency): string { ... }

/**
 * @phpstan-impure
 *
 * Explicitly marks a function that has side effects, useful when PHPStan
 * infers it as pure but it isn't.
 */
function generateToken(): string { ... }
```

## Inheritance rules

PHPDoc inheritance is **implicit**: a method that overrides or implements another method automatically inherits the parent's summary, description, `@param`, `@return`, and `@throws` tags if it has no DocBlock of its own.

Override when:

- The behavior is different from the parent.
- You need to document additional `@throws` not in the parent.
- The implementation is more restrictive or more permissive than the contract.

Use `{@inheritDoc}` inline when augmenting the parent description:

Illustrative example; not executable.

```php
/**
 * {@inheritDoc}
 *
 * Also fires a UserUpdated event after saving.
 *
 * @throws OptimisticLockException When another process modified the record.
 */
public function save(User $user): void { ... }
```

## Anti-patterns

| Anti-pattern                                                        | Fix                                                                          |
| ------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `@param int $id The id` - restates the obvious                      | Omit the description or say something useful                                 |
| Duplicating native types (`@param string $name` when already typed) | Remove the tag                                                               |
| `@return mixed` with no further detail                              | Use a union or array type shape                                              |
| `@throws \Exception` - too broad                                    | Name the specific exception class                                            |
| Missing `@throws` on a method that always throws                    | Add `@return never` instead                                                  |
| `@var mixed $x` inline in a method body                             | Use a real type; `mixed` is useless to analysis                              |
| `@template T` on a method for a class-level type parameter          | Move `@template` to the class; keep method-specific parameters on the method |
| `{@inheritDoc}` when there is no parent DocBlock                    | Remove the tag entirely                                                      |

## File-level and class-level DocBlocks

File-level (optional, placed before `declare`):

```php
<?php

/**
 * Contains the User domain entity and its value objects.
 *
 * @copyright 2024 Acme Corp
 * @license   MIT
 */

declare(strict_types=1);
```

Class-level (describe the class, not its constructor):

Illustrative example; not executable.

```php
/**
 * Represents a registered user in the system.
 *
 * A user is identified by a unique email address and may hold
 * zero or more roles. Users are created through UserService::register().
 *
 * @template-implements Equatable<User>
 */
final class User implements Equatable { ... }
```
