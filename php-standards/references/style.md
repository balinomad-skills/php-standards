# Style

Rules are sourced from PSR-1, PSR-12, and PER Coding Style 3.1. This file owns indentation detection, project-standard precedence, and the PSR-12/PER indentation default. Apply the PSR-12/PER indentation default only when neither a declared project standard nor a file or project convention applies. For existing code, follow the indentation convention precedence defined below.

## File layout

Every pure-PHP file follows this block order (omit irrelevant blocks; never reorder):

```php
<?php                          // 1. Opening tag (always lowercase)

/**                            // 2. File-level docblock (optional)
 * ...                         //    See references/phpdoc.md for content rules.
 */

declare(strict_types=1);       // 3. Declare statements

namespace Vendor\Package;       // 4. Namespace declaration

use Vendor\A\ClassA;           // 5. Class imports (alphabetical)
use Vendor\A\ClassB;

use function Vendor\A\helper;  // 6. Function imports

use const Vendor\A\CONST_X;   // 7. Constant imports
```

- Exactly one blank line between each block.
- No blank line _within_ a block.
- Closing `?>` tag MUST be omitted.
- Files MUST end with a single LF (not CRLF, not blank line).
- `declare(strict_types=1)`: no spaces, exactly this form.

## Indentation and lines

- Follow an explicit user instruction for indentation before these rules.
- Use the indentation already established in the file for edits to that file. If the file has no clear convention, use the project convention. If the project has no clear convention, use the PSR-12/PER baseline: 4 spaces per indent level and no tabs.
- For a new file in an existing project, match the project convention. If no project convention is detectable, use the PSR-12/PER baseline unless the user specifies another standard.
- A project formatter configuration (PHP CS Fixer, Pint, PHP_CodeSniffer, or EditorConfig) or a style standard declared by the project in documentation or tooling configuration defines the declared project standard. It takes precedence over the PSR-12/PER baseline.
- If the declared project standard conflicts with existing file or project indentation, ask the user whether to preserve the existing indentation for the current change or normalize the affected file or files to the declared standard. Recommend preserving the existing indentation for the current change and offering a separate normalization pass.
- If multiple project declarations conflict, ask the user which project standard applies.
- Do not ask about indentation when the existing file or project has a clear convention and no declared standard conflicts with it.
- Do not mix indentation styles in one file. Do not reformat unrelated lines unless the user explicitly approves normalization to the declared standard.
- Examples in this skill use the PSR-12/PER baseline indentation; adapt them to the project convention.
- Soft limit: 120 characters. Ideal: ≤ 80.
- No trailing whitespace.
- One statement per line.

## Keywords and types

- Reserved keywords and types: always lowercase (`int`, `bool`, `string`, …).
- Use short-form type keywords: `int` not `integer`, `bool` not `boolean`.

## Classes

```php
class ClassName extends ParentClass implements ArrayAccess, Countable
{
    // body
}
```

- `extends` and `implements` on the same line as the class name.
- Opening brace on its own line; no blank line before or after it.
- Closing brace on its own line; no blank line before it.
- Empty exception-only classes may use the abbreviated form:

```php
class NotFoundException extends RuntimeException {}
```

- `new Foo()`: parentheses always present, even with no arguments.
- On PHP 8.4 and later, omit wrapping parentheses when accessing a member immediately after instantiation: `new Foo()->method()`.
- Before PHP 8.4, use wrapping parentheses: `(new Foo())->method()`.

### Extends / implements split across lines

```php
class ClassName extends ParentClass implements
    ArrayAccess,
    Countable,
    JsonSerializable
{
    // body
}
```

### Traits

```php
class Foo
{
    use FirstTrait;
    use SecondTrait;   // one use per line

    private int $x;   // blank line after last trait use
}
```

### Properties and constants

```php
class Foo
{
    public const string VERSION = '1.0';       // typed class constant (PHP 8.3+); visibility on all constants
    public int $count = 0;                     // visibility on all properties
    public static int $instances = 0;          // static after visibility

    public private(set) string $slug;          // asymmetric visibility (PHP 8.4)
}
```

```php
// PHP 8.1 and 8.2 override: untyped class constant
class Foo
{
    public const VERSION = '1.0';
}
```

- No `var` keyword.
- No underscore prefix to signal protected/private.
- One property or constant per statement.
- Space between type declaration and property name.

### Abstract, final, static ordering

```php
abstract protected function foo(): void;    // abstract → visibility
final public static function bar(): void    // final → visibility → static
```

## Methods and functions

```php
public function fooBar(int $a, string $b = 'default'): ?string
{
    // body
}
```

- Visibility on all methods.
- Opening brace on its own line, except for a split signature list (see below).
- No space between method name and `(`.
- No space after `(` or before `)`.
- No underscore prefix to signal protected/private.

### Multi-line signatures

```php
public function longName(
    ClassTypeHint $arg1,
    string &$arg2,
    array $arg3 = [],
): string {
    // body: trailing comma on last arg when split
}
```

- Trailing comma required on the last item when the list is split.
- Closing `)` and opening `{` on the same line (separated by a space) when split.

### Nullable types

```php
public function find(?int $id): ?User { ... }
```

No space between `?` and the type.

### Union / intersection / DNF types

```php
// Union: no spaces around |
function process(int|float $n): string { ... }

// Intersection (PHP 8.1+): no spaces around &
function save(Countable&ArrayAccess $data): void { ... }

// DNF (PHP 8.2+): single union segment per line when split; intersections stay on one line
function handle(
    (Stringable&Countable)
    |array
    |null $input
): void { ... }
```

For PHP 8.1 overrides, use a union or intersection type without DNF. The union and intersection examples above are valid alternatives.

- `null` in a union MUST be last: `string|null`, not `null|string`.
- A single type unioned with `null` SHOULD use `?T` shorthand.

### Variadic and reference parameters

```php
public function merge(string ...$parts): string { ... }    // no space before ...
public function transform(string &...$parts): void { ... } // & immediately before ...
```

## Control structures

General rules:

- One space after keyword: `if (`, `for (`, `switch (`, …
- No space after opening `(` or before closing `)`.
- One space between `)` and `{`.
- Body on its own line, always braced.
- Closing `}` on its own line.

### if / elseif / else

```php
if ($a === $b) {
    bar();
} elseif ($a > $b) {   // elseif, not else if
    baz();
} else {
    qux();
}
```

Multi-line condition: boolean operator at the **start** of each continuation:

```php
if (
    $expr1
    && $expr2
    || $expr3
) {
    // body
}
```

### switch / case

```php
switch ($expr) {
    case 0:
        echo 'zero';
        break;
    case 1:
        echo 'one';
        // no break: intentional fall-through; comment required
    case 2:
        echo 'two';
        break;
    default:
        echo 'other';
        break;
}
```

### match

```php
$label = match ($status) {
    Status::PENDING    => 'Pending',
    Status::ACTIVE     => 'Active',
    default            => 'Unknown',
};
```

- Trailing comma on last arm required when expression spans multiple lines.

### for / foreach / while / do-while

```php
for ($i = 0; $i < 10; $i++) {
    doSomething($i);
}

foreach ($items as $key => $value) {
    process($key, $value);
}

while ($condition) {
    tick();
}

do {
    tick();
} while ($condition);
```

### try / catch / finally

```php
try {
    doRiskyThing();
} catch (SpecificException $e) {
    handleSpecific($e);
} catch (AnotherException|YetAnother $e) {
    handleGeneral($e);
} finally {
    cleanup();
}
```

## Closures and arrow functions

```php
$closure = function (int $a, int $b) use ($c): int {
    return $a + $b + $c;
};

$fn = fn(int $x): int => $x * 2;   // arrow function: no use clause needed
```

- No space between `function`/`fn` and `(`.
- Space before `use`.
- Trailing comma on last item in multi-line `use` list.

## Method/function call argument lists

```php
$result = foo($arg1, $arg2, $arg3);

// split when long: trailing comma required
$result = foo(
    $longArg1,
    $longerArg2,
    $muchLongerArg3,
);
```

A single multi-line argument (closure or array) does not count as "splitting the argument list":

```php
someFunction($foo, $bar, [
    'key' => 'value',
], $baz);
```

## Trailing commas

| Context        | Single-line | Multi-line |
| -------------- | ----------- | ---------- |
| Function args  | MUST NOT    | MUST       |
| Array literals | MUST NOT    | MUST       |
| `match` arms   | MUST NOT    | MUST       |
| Closure `use`  | MUST NOT    | MUST       |
| `implements`   | MUST NOT    | MUST       |

## Enums

```php
enum Status: string
{
    case Pending   = 'pending';
    case Active    = 'active';
    case Suspended = 'suspended';

    public function label(): string
    {
        return match ($this) {
            self::Pending   => 'Pending review',
            self::Active    => 'Active',
            self::Suspended => 'Suspended',
        };
    }
}
```

- Backed enums use `int` or `string` backing type.
- Methods and constants follow the same visibility and formatting rules as class methods and constants, except that non-public enum methods and constants MUST use `private`.
- Non-public enum methods and constants MUST NOT use `protected`.

## Readonly properties and classes

```php
// Readonly property (PHP 8.1+)
class Point
{
    public function __construct(
        public readonly float $x,
        public readonly float $y,
    ) {}
}

// Readonly class (PHP 8.2+): all properties implicitly readonly
readonly class Money
{
    public function __construct(
        public int $amount,
        public string $currency,
    ) {}
}
```

## Constructor property promotion

```php
class User
{
    public function __construct(
        public readonly int $id,
        public string $name,
        private ?string $email = null,
    ) {}
}
```

Prefer promotion for simple value-holding classes (DTOs, value objects). Do not use promotion when the constructor body needs non-trivial setup per property.
