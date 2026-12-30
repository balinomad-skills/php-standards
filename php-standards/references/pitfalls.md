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

**Fix**: Apply the strict equality rule in `references/types.md`. In switch statements, consider `match`, which uses strict equality.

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

Use `JSON_THROW_ON_ERROR` for JSON (see `references/encoding.md`), check return values from IO functions, and validate input everywhere else. See `references/error-handling.md`.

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

## String increment and decrement

On PHP 8.3 and later, incrementing empty or non-alphanumeric strings and decrementing empty or non-numeric strings is deprecated; on PHP 8.5 and later, incrementing non-numeric strings is also deprecated. Use `str_increment()` and `str_decrement()` for PHP 8.3 and later when incrementing alphanumeric identifiers. They throw `ValueError` for empty or invalid input. On PHP 8.1 and 8.2 override projects, treat `++`/`--` on strings as legacy and do not introduce it in new code.

```php
<?php

declare(strict_types=1);

$id = 'a9';
$id = str_increment($id); // 'b0'
$id = str_decrement($id); // 'a9'
```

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

## Static variable initializers (PHP 8.3+)

On PHP 8.3 and later, static variables may be initialized with arbitrary expressions. The initializer runs once when the function is first invoked, and the value persists across calls for the process or request. Use only deterministic initializers; do not use them for request-scoped state or side effects. On PHP 8.2 and earlier, static initializers must be constant expressions. Since PHP 8.1, an inherited method that is not overridden shares static variable storage with the parent method.

```php
<?php

declare(strict_types=1);

// BAD: the first request's token persists for later requests.
function cachedRequestToken(): string
{
    static $token = bin2hex(random_bytes(8));

    return $token;
}

// GOOD: derive request-scoped state from the caller's input.
function currentRequestToken(string $token): string
{
    return $token;
}
```

## Mutating objects stored in constants (PHP 8.6+)

On PHP 8.6 and later, objects stored in constants or class constants can be mutated directly through their properties. Do not expose mutable shared state through constants; treat constant-bound objects as immutable and return copies or immutable value objects instead.

```php
<?php

declare(strict_types=1);

const CONFIG = new \stdClass();
CONFIG->debug = true; // BAD: mutates shared constant state.

$config = clone CONFIG; // GOOD: work on a copy.
$config->debug = false;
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

This table is curated, not exhaustive. Use the detection tools in `references/toolchain.md` for broader coverage.

| API                                                                                                                                                        | Status                       | Since                                                                             | Replacement                                                                                                                                                                                                            | Notes                                                                                                                                                                                                                                                                                 |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------- | --------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `strftime()`, `gmstrftime()`                                                                                                                               | Deprecated                   | 8.1                                                                               | `date()` for locale-independent formatting; `IntlDateFormatter::format()` for locale-dependent formatting                                                                                                              | Emits `E_DEPRECATED` on 8.1-8.6.                                                                                                                                                                                                                                                      |
| `FILTER_SANITIZE_STRING`, `FILTER_SANITIZE_STRIPPED`                                                                                                       | Deprecated                   | 8.1                                                                               | Validate input and escape output for its context; use `htmlspecialchars()` for HTML output                                                                                                                             | Emits `E_DEPRECATED` on 8.1-8.6. No sanitize filter is input validation.                                                                                                                                                                                                              |
| `Serializable` without `__serialize()` and `__unserialize()`                                                                                               | Deprecated                   | 8.1                                                                               | Implement `__serialize()` and `__unserialize()`; add `Serializable` only for PHP 7 compatibility                                                                                                                       | Emits `E_DEPRECATED` on 8.1-8.6. See `## Magic methods and serialization`.                                                                                                                                                                                                            |
| `__sleep()`, `__wakeup()`                                                                                                                                  | Soft-deprecated              | 8.5                                                                               | Use `__serialize()` and `__unserialize()`                                                                                                                                                                              | No runtime diagnostic is emitted for the soft deprecation; migrate before removal. Returning a non-array from `__sleep()` also emits a warning on 8.1-8.6.                                                                                                                            |
| `strptime()`                                                                                                                                               | Deprecated                   | 8.1                                                                               | `date_parse_from_format()` for locale-independent parsing; `IntlDateFormatter::parse()` for locale-dependent parsing                                                                                                   | Emits `E_DEPRECATED` on 8.1-8.6.                                                                                                                                                                                                                                                      |
| `date_sunrise()`, `date_sunset()`                                                                                                                          | Deprecated                   | 8.1                                                                               | Use `date_sun_info()`                                                                                                                                                                                                  | Emits `E_DEPRECATED` on 8.1-8.6.                                                                                                                                                                                                                                                      |
| Passing `null` to non-nullable built-in parameters                                                                                                         | Deprecated                   | 8.1                                                                               | Pass a non-null value or make the parameter explicitly nullable; do not rely on scalar built-ins accepting `null`                                                                                                      | Emits `E_DEPRECATED` on 8.1-8.6.                                                                                                                                                                                                                                                      |
| Implicit float-to-int conversions that lose precision                                                                                                      | Deprecated                   | 8.1                                                                               | Convert explicitly only when loss is intended and validated; do not rely on implicit float array keys or int coercions                                                                                                 | Emits `E_DEPRECATED` on 8.1-8.6. PHP 8.5 also warns on lossy explicit casts and `NAN` casts.                                                                                                                                                                                          |
| Calling static methods or accessing static properties on a trait                                                                                           | Deprecated                   | 8.1                                                                               | Call or access through the class that uses the trait                                                                                                                                                                   | Emits `E_DEPRECATED` on 8.1-8.6.                                                                                                                                                                                                                                                      |
| Returning by reference from a `void` function                                                                                                              | Deprecated                   | 8.1                                                                               | Remove the by-reference return marker or change the return type                                                                                                                                                        | Emits `E_DEPRECATED` on 8.1-8.6; also emits `E_NOTICE` when called.                                                                                                                                                                                                                   |
| Autovivification from `false`                                                                                                                              | Deprecated                   | 8.1                                                                               | Initialize the value as an array before appending                                                                                                                                                                      | Emits `E_DEPRECATED` on 8.1-8.6. Null and undefined autovivification remain allowed.                                                                                                                                                                                                  |
| `ctype_*()` with non-string arguments                                                                                                                      | Deprecated                   | 8.1                                                                               | Cast the value to string or call `chr()` explicitly for a codepoint                                                                                                                                                    | Emits `E_DEPRECATED` on 8.1-8.6.                                                                                                                                                                                                                                                      |
| `mhash*()` functions and `MHASH_*` constants                                                                                                               | Deprecated                   | 8.1 (functions); 8.5 (constants)                                                  | Use `hash()`, `hash_hmac()`, `hash_init()`, or the matching `hash_*()` function                                                                                                                                        | Emits `E_DEPRECATED` on 8.1-8.6 for functions and 8.5-8.6 for constants.                                                                                                                                                                                                              |
| `mb_check_encoding()` without arguments                                                                                                                    | Deprecated                   | 8.1                                                                               | Pass the string and encoding explicitly, such as `mb_check_encoding($value, 'UTF-8')`                                                                                                                                  | Emits `E_DEPRECATED` on 8.1-8.6.                                                                                                                                                                                                                                                      |
| `PDO::FETCH_SERIALIZE`                                                                                                                                     | Deprecated                   | 8.1                                                                               | Use `PDO::FETCH_CLASS` with `__unserialize()` or map rows explicitly                                                                                                                                                   | Emits `E_DEPRECATED` when used as a fetch mode on 8.1-8.6. The numeric constant value changed in 8.5.                                                                                                                                                                                 |
| `key()`, `current()`, `next()`, `prev()`, `reset()`, `end()` on objects                                                                                    | Deprecated                   | 8.1                                                                               | Convert visible properties with `get_object_vars()` or use an `Iterator` such as `ArrayIterator`                                                                                                                       | Emits `E_DEPRECATED` on 8.1-8.6.                                                                                                                                                                                                                                                      |
| `FILE_BINARY`, `FILE_TEXT`                                                                                                                                 | Deprecated                   | 8.1                                                                               | Remove the constants; they have no effect                                                                                                                                                                              | Emits `E_DEPRECATED` on 8.1-8.6.                                                                                                                                                                                                                                                      |
| `utf8_encode()`, `utf8_decode()`                                                                                                                           | Deprecated                   | 8.2                                                                               | `mb_convert_encoding()` with explicit encodings, or `iconv()` or `UConverter::transcode()` when available                                                                                                              | Emits `E_DEPRECATED` on 8.2-8.6. These functions convert only ISO-8859-1.                                                                                                                                                                                                             |
| Dynamic property creation                                                                                                                                  | Deprecated                   | 8.2                                                                               | Declare the property; use `#[\AllowDynamicProperties]` only as a temporary legacy measure                                                                                                                              | `stdClass` is exempt. Emits `E_DEPRECATED` on 8.2-8.6.                                                                                                                                                                                                                                |
| Relative callables such as `'self::method'` or `['self', 'method']`                                                                                        | Deprecated                   | 8.2                                                                               | Use a first-class callable such as `self::method(...)` or an absolute callable such as `[self::class, 'method']`                                                                                                       | Emits `E_DEPRECATED` on 8.2-8.6. Normal callables such as `'A::method'` and `['A', 'method']` are unaffected.                                                                                                                                                                         |
| `${var}` and `${expr}` string interpolation                                                                                                                | Deprecated                   | 8.2                                                                               | Use `{$var}` or `$var`, and `{${expr}}`                                                                                                                                                                                | Emits `E_DEPRECATED` on 8.2-8.6.                                                                                                                                                                                                                                                      |
| MBString QPrint, Base64, Uuencode, and HTML-ENTITIES encodings                                                                                             | Deprecated                   | 8.2                                                                               | Use dedicated functions (`quoted_printable_*()`, `base64_*()`, `convert_uu*()`, `htmlspecialchars()`/`html_entity_decode()`) or real character encodings                                                               | Emits `E_DEPRECATED` on 8.2-8.6.                                                                                                                                                                                                                                                      |
| String increment/decrement on empty, non-numeric, or non-alphanumeric strings                                                                              | Deprecated / soft-deprecated | 8.3 (decrement and empty/non-alphanumeric increment); 8.5 (increment non-numeric) | Use `str_increment()` or `str_decrement()`                                                                                                                                                                             | `E_DEPRECATED` on 8.3-8.6 for decrement and for empty/non-alphanumeric increment; incrementing non-numeric strings is soft-deprecated without a diagnostic on 8.3-8.4 and emits `E_DEPRECATED` on 8.5-8.6.                                                                            |
| `get_class()` or `get_parent_class()` without an argument                                                                                                  | Deprecated                   | 8.3                                                                               | Use `self::class`, `static::class`, or `parent::class`; otherwise pass the object or class name                                                                                                                        | Emits `E_DEPRECATED` on 8.3-8.6.                                                                                                                                                                                                                                                      |
| `mb_strimwidth()` with negative width                                                                                                                      | Deprecated                   | 8.3                                                                               | Pass a non-negative width                                                                                                                                                                                              | Emits `E_DEPRECATED` on 8.3-8.6.                                                                                                                                                                                                                                                      |
| `ReflectionProperty::setValue()` with one argument                                                                                                         | Deprecated                   | 8.3                                                                               | Pass `null` as the first argument when setting a static property; pass an object and value otherwise                                                                                                                   | Emits `E_DEPRECATED` on 8.3-8.6.                                                                                                                                                                                                                                                      |
| `assert_options()`, `ASSERT_*` constants, and `assert.*` INI settings                                                                                      | Deprecated                   | 8.3                                                                               | Use `ini_set()` and `ini_get()` with `zend.assertions` and `assert.exception`; remove runtime assertion configuration                                                                                                  | Emits `E_DEPRECATED` on 8.3-8.6. `assert.*` INI settings are also deprecated.                                                                                                                                                                                                         |
| Implicitly nullable parameter (`Type $value = null`)                                                                                                       | Deprecated                   | 8.4                                                                               | Write `?Type $value = null` or an explicit union with `null`                                                                                                                                                           | Emits `E_DEPRECATED` on 8.4-8.6.                                                                                                                                                                                                                                                      |
| `0 ** negative` and `pow(0, negative)`                                                                                                                     | Deprecated                   | 8.4                                                                               | Use `fpow()` for IEEE 754 semantics, or guard the base and exponent                                                                                                                                                    | Emits `E_DEPRECATED` on 8.4-8.6.                                                                                                                                                                                                                                                      |
| Using `_` as a class name                                                                                                                                  | Deprecated                   | 8.4                                                                               | Rename the class; names starting with `_` are not deprecated                                                                                                                                                           | Emits `E_DEPRECATED` on 8.4-8.6.                                                                                                                                                                                                                                                      |
| `trigger_error(..., E_USER_ERROR)`                                                                                                                         | Deprecated                   | 8.4                                                                               | Throw an exception, or call `exit()` with a message when termination is intended                                                                                                                                       | Still terminates the script. Emits `E_DEPRECATED` on 8.4-8.6.                                                                                                                                                                                                                         |
| `E_STRICT`                                                                                                                                                 | Deprecated                   | 8.4                                                                               | Use `E_ALL`; `E_STRICT` notices were reclassified in PHP 7.0                                                                                                                                                           | Emits `E_DEPRECATED` on 8.4-8.6. The constant still exists.                                                                                                                                                                                                                           |
| `DatePeriod::__construct(string $isostr, int $options = 0)`                                                                                                | Deprecated                   | 8.4                                                                               | Use `DatePeriod::createFromISO8601String()` on PHP 8.3+                                                                                                                                                                | Emits `E_DEPRECATED` on 8.4-8.6.                                                                                                                                                                                                                                                      |
| `SUNFUNCS_RET_TIMESTAMP`, `SUNFUNCS_RET_STRING`, `SUNFUNCS_RET_DOUBLE`                                                                                     | Deprecated                   | 8.4                                                                               | Use `date_sun_info()` and read the result array                                                                                                                                                                        | Emits `E_DEPRECATED` on 8.4-8.6.                                                                                                                                                                                                                                                      |
| Passing incorrect option value types to hash functions                                                                                                     | Deprecated                   | 8.4                                                                               | Pass an integer `seed` for murmur/xxHash and a string `secret` for xxh3, or omit the options array                                                                                                                     | Emits `E_DEPRECATED` on 8.4-8.6; incorrect types were silently ignored before.                                                                                                                                                                                                        |
| `mysqli_ping()` or `mysqli::ping()`, `mysqli_kill()` or `mysqli::kill()`, `mysqli_refresh()` or `mysqli::refresh()`, `MYSQLI_REFRESH_*`                    | Deprecated                   | 8.4                                                                               | For ping, use a lightweight query or handle connection errors; for kill and refresh, run `KILL` or `FLUSH` SQL statements                                                                                              | Reconnect behavior was removed in 8.2.                                                                                                                                                                                                                                                |
| `mysqli_store_result()` mode parameter and `MYSQLI_STORE_RESULT_COPY_DATA`                                                                                 | Deprecated                   | 8.4                                                                               | Omit the mode parameter and remove the constant                                                                                                                                                                        | Deprecated on 8.4-8.6.                                                                                                                                                                                                                                                                |
| `lcg_value()`                                                                                                                                              | Deprecated                   | 8.4                                                                               | Use `Random\Randomizer::getFloat()`                                                                                                                                                                                    | Emits `E_DEPRECATED` on 8.4-8.6.                                                                                                                                                                                                                                                      |
| `ReflectionMethod::__construct()` with one argument                                                                                                        | Deprecated                   | 8.4                                                                               | Use `ReflectionMethod::createFromMethodName()` on PHP 8.3+                                                                                                                                                             | Emits `E_DEPRECATED` on 8.4-8.6.                                                                                                                                                                                                                                                      |
| `session_set_save_handler()` with individual callbacks or more than two arguments                                                                          | Deprecated                   | 8.4                                                                               | Implement `SessionHandlerInterface` and pass the object with `$register_shutdown = true`                                                                                                                               | Emits `E_DEPRECATED` on 8.4-8.6 when individual callbacks are supplied.                                                                                                                                                                                                               |
| `SID` constant and deprecated session identifier/trans-sid INI settings                                                                                    | Deprecated                   | 8.4                                                                               | Use `session_id()` and keep secure session settings; remove `SID` usage                                                                                                                                                | `SID` emits `E_DEPRECATED` on 8.4-8.6 when a session is active; `session.sid_length`, `session.sid_bits_per_character`, `session.use_only_cookies`, `session.use_trans_sid`, `session.trans_sid_tags`, `session.trans_sid_hosts`, and `session.referer_check` changes are deprecated. |
| Default `escape` parameter for `fputcsv()`, `fgetcsv()`, `str_getcsv()`, and SplFileObject CSV methods                                                     | Deprecated                   | 8.4                                                                               | Pass the `escape` argument explicitly, or set it with `SplFileObject::setCsvControl()`                                                                                                                                 | Emits `E_DEPRECATED` on 8.4-8.6 when omitted; SplFileObject CSV methods are also deprecated on 8.6.                                                                                                                                                                                   |
| `stream_context_set_option()` with two arguments                                                                                                           | Deprecated                   | 8.4                                                                               | Use `stream_context_set_options()` on PHP 8.3+ or the three-or-more-argument form                                                                                                                                      | Emits `E_DEPRECATED` on 8.4-8.6.                                                                                                                                                                                                                                                      |
| `unserialize()` uppercase `S` tag                                                                                                                          | Deprecated                   | 8.4                                                                               | Use the lowercase `s` tag or standard serialization                                                                                                                                                                    | Emits `E_DEPRECATED` on 8.4-8.6.                                                                                                                                                                                                                                                      |
| `xml_set_object()` and non-callable strings in `xml_set_*` handlers                                                                                        | Deprecated                   | 8.4                                                                               | Pass a callable or closure to `xml_set_*_handler()` instead                                                                                                                                                            | Emits `E_DEPRECATED` on 8.4-8.6.                                                                                                                                                                                                                                                      |
| Non-canonical cast names `(boolean)`, `(integer)`, `(double)`, `(binary)`                                                                                  | Deprecated                   | 8.5                                                                               | Use `(bool)`, `(int)`, `(float)`, `(string)`                                                                                                                                                                           | Compile-time deprecation on 8.5-8.6.                                                                                                                                                                                                                                                  |
| Producing output in user output handlers                                                                                                                   | Deprecated                   | 8.5                                                                               | Buffer output in the handler or generate output outside it                                                                                                                                                             | Emits `E_DEPRECATED` on 8.5-8.6.                                                                                                                                                                                                                                                      |
| Terminating `case` statements with a semicolon                                                                                                             | Deprecated                   | 8.5                                                                               | Terminate `case` and `default` with a colon                                                                                                                                                                            | Emits a deprecation on 8.5-8.6.                                                                                                                                                                                                                                                       |
| Backtick operator                                                                                                                                          | Deprecated                   | 8.5                                                                               | Use `shell_exec()` with strict escaping and validation; see `references/security.md`                                                                                                                                   | Emits `E_DEPRECATED` on 8.5-8.6.                                                                                                                                                                                                                                                      |
| Returning `null` from `__debugInfo()` or declaring `?array`                                                                                                | Deprecated                   | 8.5 (null return); 8.6 (`?array` return type)                                     | Return an array and declare `array` as the return type                                                                                                                                                                 | `E_DEPRECATED` on 8.5-8.6 for a null return; PHP 8.6 also deprecates nullable `?array` return types.                                                                                                                                                                                  |
| Constant redeclaration                                                                                                                                     | Deprecated                   | 8.5                                                                               | Define each constant once with `const` or `define()`                                                                                                                                                                   | Emits a warning on 8.1-8.6; PHP 8.5-8.6 message notes it will be an error in PHP 9.0.                                                                                                                                                                                                 |
| Closure binding issues                                                                                                                                     | Deprecated                   | 8.5                                                                               | Bind closures only to compatible objects and scopes; do not bind static closures or unbind `$this` from closures that use it                                                                                           | Emits a warning on 8.1-8.6; PHP 8.5-8.6 message notes it will be an error in PHP 9.0.                                                                                                                                                                                                 |
| Using `null` as an array offset or `array_key_exists()` key                                                                                                | Deprecated                   | 8.5                                                                               | Use an empty string `''` instead                                                                                                                                                                                       | Emits `E_DEPRECATED` on 8.5-8.6.                                                                                                                                                                                                                                                      |
| `DATE_RFC7231` and `DateTimeInterface::RFC7231`                                                                                                            | Deprecated                   | 8.5                                                                               | Format explicitly with `DateTimeInterface::format()` and `DateTimeZone('UTC')`, or use an appropriate alternative constant                                                                                             | Emits `E_DEPRECATED` on 8.5-8.6; the format ignores the timezone and always uses GMT.                                                                                                                                                                                                 |
| `mysqli_execute()` alias                                                                                                                                   | Deprecated                   | 8.5                                                                               | Use `mysqli_stmt_execute()`                                                                                                                                                                                            | Deprecated on 8.5-8.6.                                                                                                                                                                                                                                                                |
| `openssl_pkey_derive()` `key_length` parameter                                                                                                             | Deprecated                   | 8.5                                                                               | Omit `key_length` and use the derived key length determined by the algorithm                                                                                                                                           | Emits `E_DEPRECATED` on 8.5-8.6; the parameter is ignored or truncates the key.                                                                                                                                                                                                       |
| PDO `uri:` DSN scheme                                                                                                                                      | Deprecated                   | 8.5                                                                               | Use an explicit driver DSN from trusted configuration; never load DSNs from remote URIs                                                                                                                                | Emits `E_DEPRECATED` on 8.5-8.6; security risk.                                                                                                                                                                                                                                       |
| PDO driver-specific constants and methods (`PDO::MYSQL_*`, `PDO::PGSQL_*`, `PDO::SQLITE_*`, `PDO::pgsql*()`, `PDO::sqlite*()`, `PDO::PGSQL_TRANSACTION_*`) | Deprecated                   | 8.5                                                                               | Use the matching `Pdo\Mysql`, `Pdo\Pgsql`, or `Pdo\Sqlite` constants and methods; see `references/database.md`                                                                                                         | Emits `E_DEPRECATED` on 8.5-8.6 when used; full mapping is in the official PHP 8.5 migration guide.                                                                                                                                                                                   |
| Reflection `setAccessible()` methods                                                                                                                       | No-op, deprecated            | 8.1 no-op; 8.5 deprecated                                                         | Remove the call; reflection access is unrestricted since 8.1                                                                                                                                                           | No-op on 8.1-8.6. Emits `E_DEPRECATED` on 8.5-8.6.                                                                                                                                                                                                                                    |
| `ReflectionClass::getConstant()` for non-existent constants and `ReflectionProperty::getDefaultValue()` for properties without defaults                    | Deprecated                   | 8.5                                                                               | Check `ReflectionClass::hasConstant()` or `ReflectionProperty::hasDefaultValue()` first                                                                                                                                | Emits `E_DEPRECATED` on 8.5-8.6.                                                                                                                                                                                                                                                      |
| `spl_autoload_unregister('spl_autoload_call')`                                                                                                             | Deprecated                   | 8.5                                                                               | Iterate `spl_autoload_functions()` and unregister each callable                                                                                                                                                        | Emits `E_DEPRECATED` on 8.5-8.6.                                                                                                                                                                                                                                                      |
| `SplObjectStorage::contains()`, `attach()`, `detach()`                                                                                                     | Deprecated                   | 8.5                                                                               | Use `offsetExists()`, `offsetSet()`, `offsetUnset()`                                                                                                                                                                   | Emits `E_DEPRECATED` on 8.5-8.6.                                                                                                                                                                                                                                                      |
| `ArrayObject` and `ArrayIterator` with objects                                                                                                             | Deprecated                   | 8.5                                                                               | Convert objects with `get_object_vars()` or use an array-backed structure                                                                                                                                              | Emits `E_DEPRECATED` on 8.5-8.6.                                                                                                                                                                                                                                                      |
| `socket_set_timeout()` alias                                                                                                                               | Deprecated                   | 8.5                                                                               | Use `stream_set_timeout()`                                                                                                                                                                                             | Emits `E_DEPRECATED` on 8.5-8.6.                                                                                                                                                                                                                                                      |
| `readdir()`, `rewinddir()`, `closedir()` with `null`                                                                                                       | Deprecated                   | 8.5                                                                               | Pass the directory handle explicitly                                                                                                                                                                                   | Emits `E_DEPRECATED` on 8.5-8.6.                                                                                                                                                                                                                                                      |
| `chr()` outside 0-255 and `ord()` on non-single-byte strings                                                                                               | Deprecated                   | 8.5                                                                               | Validate the byte range before `chr()` and pass one byte to `ord()`                                                                                                                                                    | Emits `E_DEPRECATED` on 8.5-8.6.                                                                                                                                                                                                                                                      |
| `$http_response_header`                                                                                                                                    | Deprecated                   | 8.5                                                                               | Use `http_get_last_response_headers()` and `http_clear_last_response_headers()` on PHP 8.4+; otherwise keep local headers                                                                                              | Deprecated on 8.5-8.6 when populated by HTTP stream wrappers; prefer PSR-18 clients per `references/http-clients.md`.                                                                                                                                                                 |
| `curl_close()`, `curl_share_close()`, `finfo_close()`, `imagedestroy()`, `xml_parser_free()`                                                               | No-op, deprecated            | 8.0 no-op; 8.5 deprecated                                                         | Remove the call; objects are freed automatically                                                                                                                                                                       | Emits `E_DEPRECATED` on 8.5-8.6.                                                                                                                                                                                                                                                      |
| Class constant named `namespace`                                                                                                                           | Deprecated                   | 8.6                                                                               | Rename the constant, such as `NAMESPACE_NAME`                                                                                                                                                                          | Emits `E_DEPRECATED` on 8.6.                                                                                                                                                                                                                                                          |
| Returning a value from `__construct()` or `__destruct()` and generator magic methods                                                                       | Deprecated                   | 8.6                                                                               | Remove the value; use plain `return;` if needed; do not make constructors or destructors generators                                                                                                                    | Emits `E_DEPRECATED` on 8.6.                                                                                                                                                                                                                                                          |
| Function named `readonly`                                                                                                                                  | Deprecated                   | 8.6                                                                               | Rename the function; `readonly` is reserved                                                                                                                                                                            | Emits `E_DEPRECATED` on 8.6.                                                                                                                                                                                                                                                          |
| Using `let`, `is`, or `_` as identifiers                                                                                                                   | Deprecated                   | 8.6                                                                               | Rename classes, interfaces, traits, enums, functions, constants, aliases, and imports; `_()` gettext alias is not affected                                                                                             | Emits `E_DEPRECATED` on 8.6; `let` and `is` are reserved for future keywords; `_` class name deprecation from 8.4 extends to constants in 8.6.                                                                                                                                        |
| `is_a()` or `is_subclass_of()` with string when `allow_string` is false                                                                                    | Deprecated                   | 8.6                                                                               | Check `class_exists($name, false)` first, then call with `allow_string` true                                                                                                                                           | Emits `E_DEPRECATED` on 8.6.                                                                                                                                                                                                                                                          |
| `metaphone()`                                                                                                                                              | Deprecated                   | 8.6                                                                               | Use a maintained userland phonetic library                                                                                                                                                                             | Emits `E_DEPRECATED` on 8.6.                                                                                                                                                                                                                                                          |
| More than 16 filters in a `php://filter` URL                                                                                                               | Deprecated                   | 8.6                                                                               | Use `stream_filter_append()`/`stream_filter_prepend()` or configure `filter.max_filter_count` in the stream context                                                                                                    | Emits `E_DEPRECATED` on 8.6 without an explicit limit; exceeding a configured limit fails with a warning.                                                                                                                                                                             |
| Passing objects to `array_walk()`, `array_walk_recursive()`, `http_build_query()`, or `mb_convert_variables()`                                             | Deprecated                   | 8.6                                                                               | Convert with `get_object_vars()` first; for `mb_convert_variables()` use `mb_convert_encoding()`                                                                                                                       | Emits `E_DEPRECATED` on 8.6.                                                                                                                                                                                                                                                          |
| `is_double()`, `is_long()`, `is_integer()`, `doubleval()`                                                                                                  | Deprecated                   | 8.6                                                                               | Use `is_float()`, `is_int()`, `is_int()`, and `floatval()`                                                                                                                                                             | Emits `E_DEPRECATED` on 8.6.                                                                                                                                                                                                                                                          |
| `strcoll()` and `SORT_LOCALE_STRING`                                                                                                                       | Deprecated                   | 8.6                                                                               | Use `Collator::compare()` or `Collator::sort()`/`asort()`/`sortWithSortKeys()`                                                                                                                                         | Emits `E_DEPRECATED` on 8.6; locale state is process-global and comparison is not binary safe.                                                                                                                                                                                        |
| `mb_ereg*()` functions, `MB_ONIGURUMA_VERSION`, and `mbstring.regex_*` INI settings                                                                        | Deprecated                   | 8.6                                                                               | Use PCRE functions with the `u` modifier                                                                                                                                                                               | Emits `E_DEPRECATED` on 8.6 for functions; migrate away from the constant and INI settings.                                                                                                                                                                                           |
| `mysqli_get_charset()`, `mysqli::get_charset()`, `mysqli_stmt_init()`, `mysqli::stmt_init()`, `mysqli_stmt::__construct()` without query                   | Deprecated                   | 8.6                                                                               | Use `mysqli_character_set_name()`, `mysqli::prepare()`, or pass the query to the statement constructor                                                                                                                 | Deprecated on 8.6.                                                                                                                                                                                                                                                                    |
| `ReflectionProperty::setValue()`/`setRawValue()` with unrelated objects and `ReflectionMethod::invoke()`/`invokeArgs()` with an object for static methods  | Deprecated                   | 8.6                                                                               | Pass an instance of the declaring class or pass `null` for static methods                                                                                                                                              | Emits `E_DEPRECATED` on 8.6.                                                                                                                                                                                                                                                          |
| Session save handler object missing required interfaces                                                                                                    | Deprecated                   | 8.6                                                                               | Implement `SessionIdInterface::create_sid()` and `SessionUpdateTimestampHandlerInterface::validateId()`; otherwise pass a valid object handler                                                                         | Emits warnings for missing `create_sid()` and `validateId()` on 8.6 class declaration; strict mode is on by default in 8.6.                                                                                                                                                           |
| `spl_classes()`                                                                                                                                            | Deprecated                   | 8.6                                                                               | Use `ReflectionExtension::getClassNames()`                                                                                                                                                                             | Emits `E_DEPRECATED` on 8.6.                                                                                                                                                                                                                                                          |
| `spl_object_hash()`                                                                                                                                        | Deprecated                   | 8.6                                                                               | Use `spl_object_id()`                                                                                                                                                                                                  | Emits `E_DEPRECATED` on 8.6. The hash has been a reformatted object ID since 8.1.                                                                                                                                                                                                     |
| `ArrayIterator` flag, sort, and serialize methods                                                                                                          | Deprecated                   | 8.6                                                                               | Use `ArrayObject` methods or array functions; affected methods are `getFlags()`, `setFlags()`, `asort()`, `ksort()`, `uasort()`, `uksort()`, `natsort()`, `natcasesort()`, `serialize()`, `unserialize()`              | Emits `E_DEPRECATED` on 8.6.                                                                                                                                                                                                                                                          |
| `SplFileObject` CSV methods                                                                                                                                | Deprecated                   | 8.6                                                                               | Use `fgetcsv()` and `fputcsv()` on a stream                                                                                                                                                                            | Emits `E_DEPRECATED` on 8.6.                                                                                                                                                                                                                                                          |
| `return` inside `finally`                                                                                                                                  | Deprecated                   | 8.6                                                                               | Move the return after the `try`/`catch`/`finally` block                                                                                                                                                                | Compile-time deprecation on 8.6. It can discard exceptions or overwrite results.                                                                                                                                                                                                      |
| Third argument to `define()`                                                                                                                               | Deprecated                   | 8.6                                                                               | Use two-argument `define()` or `const`; omit the third argument                                                                                                                                                        | Passing `true` has emitted a warning since 8.0; deprecation on 8.6.                                                                                                                                                                                                                   |
| `libxml_disable_entity_loader()`                                                                                                                           | Deprecated                   | 8.0                                                                               | Omit `LIBXML_NOENT` and DTD flags for untrusted XML; when entity substitution is required, use `LIBXML_NO_XXE` if `defined()` (PHP 8.4+ with libxml 2.13.0+) or `libxml_set_external_entity_loader()` returning `null` | Security details in `references/security.md`. Emits `E_DEPRECATED` on 8.1-8.6. Does not prevent XXE with `LIBXML_NOENT`.                                                                                                                                                              |
| `preg_replace()` with `/e`                                                                                                                                 | Removed                      | 7.0                                                                               | Use `preg_replace_callback()`                                                                                                                                                                                          | Security details in `references/security.md`. Emits a runtime warning on 8.1-8.6: the `/e` message on 8.1-8.3, `Unknown modifier 'e'` on 8.4-8.6.                                                                                                                                     |
