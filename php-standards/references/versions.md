# Versions

Features are tagged with their minimum version. This table is not exhaustive. Tool and package PHP compatibility is in the compatibility table in `references/toolchain.md`.

| Feature                                                                                                                                                                                                                                                                                                              | Minimum version             |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------- |
| Enums, readonly properties, intersection types, `never`, first-class callable syntax, `new` in initializers, fibers, final class constants                                                                                                                                                                           | **8.1** (EOL override only) |
| Readonly classes, DNF types, `true`/`false`/`null` standalone types, `#[\SensitiveParameter]`, constants in traits, enum properties in constant expressions                                                                                                                                                          | **8.2** (EOL override only) |
| Typed class constants, `#[\Override]` on methods, readonly property reinitialization during cloning, anonymous readonly classes, dynamic class constant fetch `C::{$name}`, arbitrary static variable initializers, `json_validate()`, `mb_str_pad()`, `str_increment()`, `str_decrement()`                          | **8.3** (default baseline)  |
| Property hooks, asymmetric visibility, chaining `new` expressions without wrapping parentheses, `#[\Deprecated]`, lazy objects, `array_find()`/`array_find_key()`/`array_any()`/`array_all()`, `mb_trim()`/`mb_ltrim()`/`mb_rtrim()`/`mb_ucfirst()`/`mb_lcfirst()`, `RoundingMode`, `fpow()`, `request_parse_body()` | **8.4**                     |
| Pipe operator `\|>`, casts, closures, and first-class callables in constant expressions, `#[\NoDiscard]`, `(void)`, attributes on compile-time non-class constants, `#[\Override]` on properties, static asymmetric visibility, final promoted properties, `clone()` with properties                                 | **8.5**                     |
| Default values for readonly properties, reference assignment on `WeakMap`, `__debugInfo()` on enums, `#[\Override]` on class constants and enum cases, partial function application, mutating objects stored in constants, endianness modifiers for `pack()`/`unpack()`                                              | **8.6**                     |

## Applying the version table

The fixed project PHP version from the `SKILL.md` session-start protocol controls eligibility. A feature is available when its minimum version is less than or equal to the fixed version.

- `(EOL override only)` rows apply only to end-of-life PHP 8.1 and 8.2 override projects and trigger the end-of-life warning in `SKILL.md`.
- `(default baseline)` applies to every non-override project: the PHP 8.3 baseline and all later fixed versions.
- Feature rows above the fixed version require the separate annotated block described in `SKILL.md`. Do not present them as valid for the main answer.

For a PHP 8.3 project, this typed constant is valid in the main answer:

```php
<?php

declare(strict_types=1);

class Config
{
    public const int TIMEOUT = 30;
}
```

Do not add PHP 8.4 property hooks to the main answer for that project. Show them only in a separate annotated block when a compatible solution exists:

```php
<?php

declare(strict_types=1);

// PHP 8.4+ separate block: property hook.
class Config
{
    public int $timeout = 30 {
        set => max(1, $value);
    }
}
```

For the curated deprecated, removed, and no-op API table, see `references/pitfalls.md`; for tool and package compatibility, see `references/toolchain.md`.

## Deprecated APIs

Do not use deprecated, soft-deprecated, removed, or no-op APIs for the declared PHP version in new or changed code. Flag existing usage and recommend the replacement.

```php
// BAD: strftime() is deprecated on PHP 8.1+.
$label = strftime('%Y-%m-%d');

// GOOD: date() is locale-independent on every supported version.
$label = date('Y-m-d');
```

This file owns the deprecated-API prohibition and replacement example. `references/pitfalls.md` owns the curated API table and per-API replacements; `references/toolchain.md` owns detection tools.

## Exact PHP version changes

The official migration guides are operational lookup pointers. Each hub links to its new-features, incompatible, deprecated, and other-changes pages.

For migrations from PHP versions before 8.1, use the migration guides listed in the [PHP manual appendices](https://www.php.net/manual/en/appendices.php).

- [PHP 8.1 migration guide](https://www.php.net/manual/en/migration81.php)
- [PHP 8.2 migration guide](https://www.php.net/manual/en/migration82.php)
- [PHP 8.3 migration guide](https://www.php.net/manual/en/migration83.php)
- [PHP 8.4 migration guide](https://www.php.net/manual/en/migration84.php)
- [PHP 8.5 migration guide](https://www.php.net/manual/en/migration85.php)
- [PHP 8.6 migration guide](https://www.php.net/manual/en/migration86.php)
- [PHP supported versions](https://www.php.net/supported-versions.php)

When a task needs exact feature availability, incompatible-change, or deprecation detail beyond the bundled table and rules, consult the official migration guide for the fixed PHP version and verify with the installed PHP runtime where possible. If web access is unavailable, rely on bundled rules, do not invent feature availability, and report the limitation or ask the user.
