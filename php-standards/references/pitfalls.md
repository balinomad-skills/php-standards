# Pitfalls

Common PHP mistakes, their root causes, and correct alternatives.

## Loose comparison (`==`) type juggling

PHP's `==` coerces types before comparing. The results are often surprising:

```php
0 == "foo";        // false
0 == "";           // false
"1" == "01";       // true  (numeric strings)
"10" == "1e1";     // true  (scientific notation)
100 == "1e2";      // true
null == false;     // true
null == 0;         // true
null == "";        // true
false == [];       // true
true == "string";  // true
```

**Fix**: Use `===` for all comparisons unless type coercion is intentional and documented. In switch statements, consider `match` (which uses strict equality).

## Integer overflow and large numbers

PHP `int` is 64-bit on 64-bit systems, but arithmetic on very large numbers silently overflows to `float`, losing precision:

```php
$big = PHP_INT_MAX + 1;
var_dump($big);  // float, not an integer any more
```

**Fix**: Use the `bcmath` or `gmp` extensions for arbitrary-precision arithmetic.

## Reference assignment in loops

`foreach` by reference retains the reference after the loop ends:

```php
// BAD: the reference survives the loop
$items = [1, 2, 3];
foreach ($items as &$item) {
    $item *= 2;
}
// $item is still a reference to $items[2]
$item = 99;
var_dump($items); // [2, 4, 99], the last element is corrupted
```

```php
// GOOD: unset the reference immediately after the loop
$items = [1, 2, 3];
foreach ($items as &$item) {
    $item *= 2;
}
unset($item);
$item = 99;
var_dump($items); // [2, 4, 6]
```

Better: avoid by-reference `foreach` unless mutation is the explicit goal.

## Silenced errors (`@`)

The `@` error suppression operator hides errors instead of fixing them. It makes debugging extremely difficult:

```php
// BAD: hides a read failure
$contents = @file_get_contents($path);

// GOOD: check the return value and throw on failure
$contents = file_get_contents($path);
if ($contents === false) {
    throw new \RuntimeException("Could not read file: $path");
}
```

Never use `@`. Use `JSON_THROW_ON_ERROR` for JSON, check return values from IO functions, and validate input everywhere else. See `references/error-handling.md`.

## `json_decode` silent failure

Without `JSON_THROW_ON_ERROR`, `json_decode` returns `null` on failure, indistinguishable from a valid JSON `null` value:

```php
// BAD: silent null on parse error
$data = json_decode($input);

// GOOD: exception on parse error
$data = json_decode($input, true, 512, JSON_THROW_ON_ERROR);
```

## `strtotime` and date parsing fragility

`strtotime` parses English textual date and time descriptions. It accepts ambiguous formats and uses the default timezone unless the input includes one:

```php
strtotime('01/02/03'); // ambiguous date order

// GOOD: explicit format, with a check for parse errors and warnings
$date = \DateTimeImmutable::createFromFormat('!d/m/Y', '01/02/2024');
if ($date === false) {
    throw new \InvalidArgumentException('Invalid date');
}

$errors = \DateTimeImmutable::getLastErrors();
if ($errors !== false && ($errors['warning_count'] > 0 || $errors['error_count'] > 0)) {
    throw new \InvalidArgumentException('Invalid date');
}
```

`createFromFormat` returns `false` when it cannot parse the input. For out-of-range dates, it returns a normalized date with warnings. On PHP 8.1, `getLastErrors()` returns an array with zero counts when there are no errors; on PHP 8.2 and later, it returns `false`. Handle both return shapes.

Prefer `DateTimeImmutable` over `DateTime`; it prevents accidental mutation.

## Mutable `DateTime`

```php
// BAD: $date is mutated; $tomorrow is the same object
$date     = new \DateTime('today');
$tomorrow = $date->modify('+1 day');

// GOOD: DateTimeImmutable always returns a new instance
$date     = new \DateTimeImmutable('today');
$tomorrow = $date->modify('+1 day');  // $date is unchanged
```

## Type coercion with `array_keys` / `in_array`

`in_array` and `array_keys` use loose comparison by default:

```php
in_array('1', [1]);        // true
in_array('1', [1], true);  // false

array_keys([1, '1'], 1);        // [0, 1]
array_keys([1, '1'], 1, true);  // [0]
```

**Fix**: Pass `true` as the third argument to `in_array` and `array_keys` for strict comparison.

## Accidental global state via `static` properties

Static properties are shared across the entire process. Tests that modify static state leak into subsequent tests:

```php
// BAD: untestable, shared state
class GlobalConfig
{
    private static array $data = [];

    public static function set(string $key, mixed $value): void
    {
        self::$data[$key] = $value;
    }
}
```

```php
// GOOD: inject configuration
class Config
{
    public function __construct(private array $data) {}

    public function get(string $key, mixed $default = null): mixed
    {
        return $this->data[$key] ?? $default;
    }
}
```

## Late static binding misuse

Using `self::` in an inheritable method returns the class where the method is defined, not the calling class:

```php
// BAD: self returns the defining class
class Base
{
    public static function create(): self
    {
        return new self();
    }
}

class Child extends Base {}

$child = Child::create();
get_class($child); // 'Base', not 'Child'
```

**Fix**: Use `static` for late static binding. Make the base class `final` if it should not be extended.

```php
// GOOD: static returns the called class
class Base
{
    public static function create(): static
    {
        return new static();
    }
}

class Child extends Base {}

$child = Child::create();
get_class($child); // 'Child'
```

## Undefined variable / index access

PHP emits a warning when code reads an undefined variable or array key on PHP 8.1 through 8.6. The expression evaluates to `null`, and execution continues. `declare(strict_types=1)` does not change this.

```php
// BAD: warning when 'name' is absent
$name = $_GET['name'];

// GOOD: check presence and validate the type
$name = $_GET['name'] ?? null;
if (!is_string($name)) {
    throw new \InvalidArgumentException('Invalid name');
}
```

`FILTER_SANITIZE_SPECIAL_CHARS` is not input validation and can return `false` for array input. Validate input and escape output at the point of use; see `references/security.md`.

## Integer division

PHP's `/` always returns `float` when the result is fractional:

```php
var_dump(7 / 2);   // float(3.5), not int(3)

// When you need integer division:
intdiv(7, 2);  // int(3)
(int)(7 / 2);  // int(3), but can lose precision for large values
```

## `empty()` hiding bugs

`empty()` returns `true` for `0`, `0.0`, `"0"`, `""`, `[]`, `null`, and `false`. This is too broad and hides logic errors. `empty()` does not emit a warning for an undefined variable, which can hide typos:

```php
// AMBIGUOUS: is 0 a valid user ID?
if (empty($userId)) {
    // handle a missing or empty value
}

// EXPLICIT
if ($userId === null || $userId === '') {
    // handle a missing or empty value
}
if ($userId === 0) {
    // handle the valid zero ID
}
```

Avoid `empty()` on variables with known types. Use explicit comparisons.

## Magic methods and serialization

Use `__serialize()` and `__unserialize()` for serialization in PHP 8.1 and later. A class that implements `Serializable` without these methods emits a deprecation warning. `__sleep()` and `__wakeup()` are soft-deprecated as of PHP 8.5.

```php
// GOOD: use __serialize() and __unserialize()
class Credential
{
    private int $id;

    public function __construct(int $id)
    {
        $this->id = $id;
    }

    public function __serialize(): array
    {
        return ['id' => $this->id]; // omit sensitive fields
    }

    public function __unserialize(array $data): void
    {
        $id = $data['id'] ?? null;
        if (!is_int($id)) {
            throw new \InvalidArgumentException('Invalid serialized credential.');
        }
        $this->id = $id;
    }

    public function id(): int
    {
        return $this->id;
    }
}
```

Never deserialize untrusted user input; it can lead to remote code execution. Use JSON instead.

## Deprecated, removed, and no-op APIs

This table is curated, not exhaustive. Treat deprecated, soft-deprecated, removed, and no-op APIs for the declared PHP version as defects in new or changed code. Use the detection tools in `references/toolchain.md` for broader coverage.

| API                                                                                                                                     | Status            | Since                     | Replacement                                                                                                                                                                                                            | Notes                                                                                                                                             |
| --------------------------------------------------------------------------------------------------------------------------------------- | ----------------- | ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| `strftime()`, `gmstrftime()`                                                                                                            | Deprecated        | 8.1                       | `date()` for locale-independent formatting; `IntlDateFormatter::format()` for locale-dependent formatting                                                                                                              | Emits `E_DEPRECATED` on 8.1-8.6.                                                                                                                  |
| `FILTER_SANITIZE_STRING`, `FILTER_SANITIZE_STRIPPED`                                                                                    | Deprecated        | 8.1                       | Validate input and escape output for its context; use `htmlspecialchars()` for HTML output                                                                                                                             | Emits `E_DEPRECATED` on 8.1-8.6. No sanitize filter is input validation.                                                                          |
| `utf8_encode()`, `utf8_decode()`                                                                                                        | Deprecated        | 8.2                       | `mb_convert_encoding()` with explicit encodings, or `iconv()` or `UConverter::transcode()` when available                                                                                                              | Emits `E_DEPRECATED` on 8.2-8.6. These functions convert only ISO-8859-1.                                                                         |
| `Serializable` without `__serialize()` and `__unserialize()`                                                                            | Deprecated        | 8.1                       | Implement `__serialize()` and `__unserialize()`; add `Serializable` only for PHP 7 compatibility                                                                                                                       | Emits `E_DEPRECATED` on 8.1-8.6. See `## Magic methods and serialization`.                                                                        |
| `__sleep()`, `__wakeup()`                                                                                                               | Soft-deprecated   | 8.5                       | Use `__serialize()` and `__unserialize()`                                                                                                                                                                              | No runtime diagnostic is emitted; migrate before removal.                                                                                         |
| Dynamic property creation                                                                                                               | Deprecated        | 8.2                       | Declare the property; use `#[\AllowDynamicProperties]` only as a temporary legacy measure                                                                                                                              | `stdClass` is exempt. Emits `E_DEPRECATED` on 8.2-8.6.                                                                                            |
| `get_class()` or `get_parent_class()` without an argument                                                                               | Deprecated        | 8.3                       | Use `self::class`, `static::class`, or `parent::class`; otherwise pass the object or class name                                                                                                                        | Emits `E_DEPRECATED` on 8.3-8.6.                                                                                                                  |
| `assert_options()`, `ASSERT_*` constants                                                                                                | Deprecated        | 8.3                       | Use `ini_set()` and `ini_get()` with `zend.assertions` and `assert.exception`; remove runtime assertion configuration                                                                                                  | Emits `E_DEPRECATED` on 8.3-8.6.                                                                                                                  |
| Implicitly nullable parameter (`Type $value = null`)                                                                                    | Deprecated        | 8.4                       | Write `?Type $value = null` or an explicit union with `null`                                                                                                                                                           | Emits `E_DEPRECATED` on 8.4-8.6.                                                                                                                  |
| `trigger_error(..., E_USER_ERROR)`                                                                                                      | Deprecated        | 8.4                       | Throw an exception, or call `exit()` with a message when termination is intended                                                                                                                                       | Still terminates the script. Emits `E_DEPRECATED` on 8.4-8.6.                                                                                     |
| `mysqli_ping()` or `mysqli::ping()`, `mysqli_kill()` or `mysqli::kill()`, `mysqli_refresh()` or `mysqli::refresh()`, `MYSQLI_REFRESH_*` | Deprecated        | 8.4                       | For ping, use a lightweight query or handle connection errors; for kill and refresh, run `KILL` or `FLUSH` SQL statements                                                                                              | Reconnect behavior was removed in 8.2.                                                                                                            |
| `E_STRICT`                                                                                                                              | Deprecated        | 8.4                       | Use `E_ALL`; `E_STRICT` notices were reclassified in PHP 7.0                                                                                                                                                           | Emits `E_DEPRECATED` on 8.4-8.6. The constant still exists.                                                                                       |
| Reflection `setAccessible()` methods                                                                                                    | No-op, deprecated | 8.1 no-op; 8.5 deprecated | Remove the call; reflection access is unrestricted since 8.1                                                                                                                                                           | No-op on 8.1-8.6. Emits `E_DEPRECATED` on 8.5-8.6.                                                                                                |
| `curl_close()`, `curl_share_close()`, `finfo_close()`, `imagedestroy()`, `xml_parser_free()`                                            | No-op, deprecated | 8.0 no-op; 8.5 deprecated | Remove the call; objects are freed automatically                                                                                                                                                                       | Emits `E_DEPRECATED` on 8.5-8.6.                                                                                                                  |
| Non-canonical cast names `(boolean)`, `(integer)`, `(double)`, `(binary)`                                                               | Deprecated        | 8.5                       | Use `(bool)`, `(int)`, `(float)`, `(string)`                                                                                                                                                                           | Compile-time deprecation on 8.5-8.6.                                                                                                              |
| `spl_object_hash()`                                                                                                                     | Deprecated        | 8.6                       | Use `spl_object_id()`                                                                                                                                                                                                  | Emits `E_DEPRECATED` on 8.6. The hash has been a reformatted object ID since 8.1.                                                                 |
| `return` inside `finally`                                                                                                               | Deprecated        | 8.6                       | Move the return after the `try`/`catch`/`finally` block                                                                                                                                                                | Compile-time deprecation on 8.6. It can discard exceptions or overwrite results.                                                                  |
| Third argument to `define()`                                                                                                            | Deprecated        | 8.6                       | Use two-argument `define()` or `const`; omit the third argument                                                                                                                                                        | Passing `true` has emitted a warning since 8.0; deprecation on 8.6.                                                                               |
| `libxml_disable_entity_loader()`                                                                                                        | Deprecated        | 8.0                       | Omit `LIBXML_NOENT` and DTD flags for untrusted XML; when entity substitution is required, use `LIBXML_NO_XXE` if `defined()` (PHP 8.4+ with libxml 2.13.0+) or `libxml_set_external_entity_loader()` returning `null` | Security details in `references/security.md`. Emits `E_DEPRECATED` on 8.1-8.6. Does not prevent XXE with `LIBXML_NOENT`.                          |
| `preg_replace()` with `/e`                                                                                                              | Removed           | 7.0                       | Use `preg_replace_callback()`                                                                                                                                                                                          | Security details in `references/security.md`. Emits a runtime warning on 8.1-8.6: the `/e` message on 8.1-8.3, `Unknown modifier 'e'` on 8.4-8.6. |
