# Version Features

This file owns cross-version language and library rules that have no existing topic owner. For version eligibility, see `references/versions.md`. For PHP 8.4 property hooks and asymmetric visibility, see `references/types.md`; for `#[\Deprecated]`, see `references/phpdoc.md`; for new-expression chaining, see `references/style.md`; for multibyte string helpers, see `references/encoding.md`; for `exit()`, see `references/cli-applications.md`.

## `#[\Override]` on overriding declarations

On PHP 8.3 and later, use `#[\Override]` on a method that overrides a parent or interface method. On PHP 8.5 and later, apply it to an overriding property (`#[\Override] protected string $name;`); on PHP 8.6 and later, apply it to an overriding class constant or enum case (`#[\Override] public const VERSION = '2.0';`). PHP raises a compile-time error when no matching parent or interface declaration exists. Do not put `#[\Override]` on `__construct()`; constructors are exempt from signature checks and applying the attribute errors.

```php
<?php
declare(strict_types=1);
class Base
{
    public function save(): void {}
}
final class Child extends Base
{
    #[\Override]
    public function save(): void {}
}
```

## Dynamic class constant fetch (PHP 8.3+)

Use `ClassName::{$name}` only when `$name` comes from a closed allowlist or another trusted source. Never interpolate untrusted input into the constant name. `constant()` is an alternative only with the same validation.

```php
<?php
declare(strict_types=1);
$allowed = ['FETCH_ASSOC'];
$name = 'FETCH_ASSOC';
if (!in_array($name, $allowed, true)) {
    throw new \InvalidArgumentException('Unknown constant');
}
echo PDO::{$name};
```

## Array predicate helpers (PHP 8.4+)

Use `array_find()`, `array_find_key()`, `array_any()`, and `array_all()` for single-pass predicate searches instead of hand-written loops. `array_find()` returns the first matching value or `null`; `array_find_key()` returns its key or `null`; `array_any()` returns `false` when no element matches; `array_all()` returns `true` only when every element matches.

```php
<?php
declare(strict_types=1);
$users = [['id' => 1, 'active' => false], ['id' => 2, 'active' => true]];
$active = array_find($users, static fn (array $user): bool => $user['active']); // ['id' => 2, ...]
$key = array_find_key($users, static fn (array $user): bool => $user['active']); // 1
$missing = array_find($users, static fn (array $user): bool => $user['id'] === 9); // null
$hasActive = array_any($users, static fn (array $user): bool => $user['active']); // true
$allActive = array_all($users, static fn (array $user): bool => $user['active']); // false
```

## Pipe operator (PHP 8.5+)

Use `|>` with a callable that accepts the piped value and has no more than one required parameter. Functions that take a value by reference are rejected. Wrap an arrow function in parentheses on the right-hand side. On PHP 8.5, use a closure when the call needs multiple arguments; on PHP 8.6 and later, use partial function application.

```php
<?php
declare(strict_types=1);
$result = ' hello ' |> trim(...) |> strtoupper(...);
$masked = 'abc' |> (static fn (string $value): string => str_replace('b', '*', $value));
```

## Constant expressions (PHP 8.5+)

On PHP 8.5 and later, constant expressions may contain casts, static anonymous functions (`static function`), and first-class callables. Arrow functions are not accepted in constant expressions. On PHP 8.4 and earlier these expressions fail at compile time.

```php
<?php
declare(strict_types=1);
const RATE = (float) 1 / 4;
const TWICE = static function (int $value): int { return $value * 2; };
const LENGTH = strlen(...);
echo (TWICE)(2), ' ', (LENGTH)('abc'), ' ', RATE;
```

## Attributes on compile-time non-class constants (PHP 8.5+)

Place attributes on compile-time constants declared with `const` only on PHP 8.5 and later. Attributes are not supported on constants created by `define()`.

```php
<?php
declare(strict_types=1);
#[\Deprecated(message: 'Use NEW_LIMIT', since: '2.0')]
const OLD_LIMIT = 10;
```

## Partial function application (PHP 8.6+)

On PHP 8.6 and later, replace one later argument with `?` or all remaining arguments with `...` to create a Closure. A `?` placeholder creates a required parameter even when the original parameter is optional. `...` preserves defaults and variadic behavior and must be last. Named placeholders reorder Closure parameters. Provided arguments evaluate once when the Closure is created. Extra arguments are ignored unless `...` is used. Do not combine placeholders with `new`, the nullsafe operator, argument unpacking, or scope-inspecting functions such as `compact()` and `extract()`. The Closure is created immediately, unlike an arrow function whose body runs on each call.

```php
<?php
declare(strict_types=1);
$one = trim(?, ' ');
$rest = max(1, ...);
$replace = str_replace(subject: ?, search: ?, replace: '');
echo $one('  x  '), ' ', $rest(2, 3), ' ', $replace('a-b-c', '-');
```
