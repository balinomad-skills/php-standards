# Portability

This file owns universal PHP runtime portability rules for capability detection, required and optional extensions, fallbacks, operating-system differences, architecture assumptions, and supported-platform test expectations. For PHP feature and syntax compatibility by version, see `references/versions.md`. For required `ext-*` declarations and Composer platform checks, see `references/packages.md`. For security-specific extension checks, secure fallbacks, temporary files, and POSIX versus Windows permissions, see `references/security.md`. For character encoding and encoding conversion, see `references/encoding.md`. For CI execution and PHP version matrices, see `references/ci.md`. For platform-specific cache behavior, see `references/performance.md`. For integer overflow and large-number handling, see `references/pitfalls.md`. For CLI signal shutdown flow and command entrypoints, see `references/cli-applications.md`.

## Capability detection

- Prefer portable core or bundled APIs when they meet the requirement. Probe the runtime only for an optional capability or a capability that depends on configuration or the build.
- Check the specific symbol that the code uses. Use `function_exists()` for functions, `class_exists()` for classes, `interface_exists()` for interfaces, `trait_exists()` for traits, `enum_exists()` for enums, and `defined()` for constants. Use `extension_loaded()` only when the extension itself is the capability and no specific symbol proves it.
- Pass fully qualified names to `function_exists()` and `defined()`. Example: check `function_exists('Vendor\\Package\\helper')` or `defined(__NAMESPACE__ . '\\FLAG')`. `defined()` does not resolve an unqualified name against the current namespace. It checks constants, class constants, and enum cases.
- Do not infer availability from the operating system or from an extension check. A loaded extension does not prove that a specific function, class, constant, or build option is available.
- A passing symbol check does not prove the symbol is usable. Some functions exist but remain unusable because of configuration or compile options. Check return values and handle failures at the call boundary. Example: `function_exists('openssl_encrypt')` can be true when the requested cipher is unavailable; check the cipher list and handle the failure at the call boundary. See `references/security.md`.
- Since PHP 8.0, `disable_functions` removes the definition of a disabled internal function. `function_exists()` returns `false` for that function even when its extension remains loaded.
- Do not call `dl()` at runtime. Provision extensions through the runtime configuration and declare required extensions in `composer.json` as described in `references/packages.md`.

| Capability | Direct check                    | Notes                                                                                                                                    |
| ---------- | ------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Function   | `function_exists('name')`       | Checks internal and user-defined functions. Returns `false` for internal functions disabled by `disable_functions` in PHP 8.0 and later. |
| Class      | `class_exists(Name::class)`     | Checks a class and triggers autoloading by default.                                                                                      |
| Interface  | `interface_exists(Name::class)` | Checks an interface and triggers autoloading by default.                                                                                 |
| Trait      | `trait_exists(Name::class)`     | Checks a trait and triggers autoloading by default.                                                                                      |
| Enum       | `enum_exists(Name::class)`      | Checks an enum. Available in PHP 8.1 and later.                                                                                          |
| Constant   | `defined('NAME')`               | Checks constants, class constants, and enum cases. Qualify namespaced constants.                                                         |
| Extension  | `extension_loaded('name')`      | Coarse check. Use only when no specific symbol proves the capability.                                                                    |

`class_exists()`, `interface_exists()`, `trait_exists()`, and `enum_exists()` accept an optional autoload argument. Pass `false` only when checking an internal or already loaded symbol and you must avoid autoloading.

```php
<?php

declare(strict_types=1);

// BAD: the standard extension remains loaded when proc_open() is disabled.
$hasProcessSupport = extension_loaded('standard');

// GOOD: check the function that the code calls.
$hasProcessSupport = function_exists('proc_open');
if (!$hasProcessSupport) {
    throw new \RuntimeException('proc_open() is required.');
}
```

## Required and optional capabilities

- Declare required extensions and run Composer platform checks as described in `references/packages.md`.
- Detect a required capability once at startup or in the adapter or factory that constructs the dependency. Throw a clear exception when it is missing. Do not repeat capability checks throughout domain code.
- Isolate capability detection behind an injectable adapter or factory so tests can exercise both the available and unavailable paths:

```php
<?php

declare(strict_types=1);

final class CapabilityCheck
{
    public function __construct(private readonly \Closure $functionExists) {}

    public function hasFunction(string $function): bool
    {
        return ($this->functionExists)($function);
    }
}

$production = new CapabilityCheck(\Closure::fromCallable('function_exists'));
$testUnavailable = new CapabilityCheck(static fn (string $function): bool => false);

if (!$production->hasFunction('proc_open')) {
    throw new \RuntimeException('proc_open() is required.');
}

if ($testUnavailable->hasFunction('proc_open')) {
    throw new \LogicException('The test probe must report proc_open() as unavailable.');
}
```

- Use an optional fallback only when it preserves the required behavior and security. If no safe fallback exists, throw an exception. Never silently skip validation, authentication, encryption, or integrity checks. Example: an optional cryptography feature must use a security-approved fallback or fail, not a weaker algorithm. For security-sensitive checks and fallbacks, see `references/security.md`.

## Operating-system differences

- Prefer a capability check to an OS-name branch. Example: check `function_exists('pcntl_signal')`, not `PHP_OS_FAMILY === 'Linux'`.
- Use `PHP_OS_FAMILY` only when a platform difference is unavoidable and cannot be probed. Its values are `Windows`, `BSD`, `Darwin`, `Solaris`, `Linux`, and `Unknown`. It identifies the operating system family PHP was built for. Do not parse `PHP_OS` or `php_uname()` to infer whether a function or extension is available.
- Build filesystem paths with `DIRECTORY_SEPARATOR`, path lists with `PATH_SEPARATOR`, and URLs with `/`. Do not hardcode `/` or `\` as a filesystem separator.
- Preserve filename case. Avoid filenames that differ only by case. Example: do not create both `User.php` and `user.php` in one directory; a case-insensitive filesystem treats them as the same path and breaks PSR-4 autoloading. For PSR-4 path and class case rules, see `references/project-structure.md`.
- Use `PHP_EOL` only for local text files that follow the host platform. Use the explicit line ending required by the protocol or format, such as `"\n"` for NDJSON or `"\r\n"` for a protocol that requires CRLF.
- For temporary files and POSIX versus Windows permissions, see `references/security.md`. For character encoding, see `references/encoding.md`.

```php
<?php

declare(strict_types=1);

$exportPath = implode(DIRECTORY_SEPARATOR, [__DIR__, 'storage', 'exports', 'report.csv']);
$sourcePath = implode(DIRECTORY_SEPARATOR, [__DIR__, 'src']);
$vendorPath = implode(DIRECTORY_SEPARATOR, [__DIR__, 'vendor']);
$includePath = implode(PATH_SEPARATOR, [$sourcePath, $vendorPath]);
// URL paths always use / on every platform.
$requestPath = '/api/v1/orders';
$protocolLineEnding = "\r\n";
$localTextLineEnding = PHP_EOL;
```

## OS-specific APIs and architecture

- Guard functions from optional or single-platform extensions before calling them. `pcntl` is not available on Windows and is not enabled by default. `posix` can be disabled at compile time. Internal functions can be disabled with `disable_functions`. Use a capability check and an explicit fallback or failure.
- Do not assume 64-bit integers. Use `PHP_INT_SIZE` or `PHP_INT_MAX` when behavior depends on integer width. Use strings or fixed-width representations for identifiers and values that can exceed `PHP_INT_MAX`. See `references/pitfalls.md` and `references/encoding.md`.
- Use the input or format's explicit byte order and width when reading or writing binary data. Do not rely on the host architecture. Example: document each field's byte width and endianness in a binary protocol and use matching conversion code.
- For functions migrated from resources to objects, check for `false` or `null` instead of `is_resource()`. PHP 8.1 migrated FileInfo, FTP, IMAP, LDAP, PgSQL, and PSpell resources to objects; PHP 8.4 migrated DBA and ODBC resources and SOAP URL and SDL handles. Example: `$info = finfo_open(FILEINFO_MIME_TYPE); if ($info === false) { throw new RuntimeException('Cannot open finfo'); }`, not `is_resource($info)`.
- On PHP 8.6 and later, put `<` or `>` immediately after `s`, `S`, `l`, `L`, `q`, `Q`, `f`, or `d` in `pack()` and `unpack()` format strings to select little-endian or big-endian byte order. Other format codes reject the modifier with `ValueError`. On PHP 8.5 and earlier, use explicit byte-order codes such as `N`, `V`, `J`, `P`, `g`, `G`, `e`, and `E`. On PHP 8.6, a `<` or `>` immediately following a format code is parsed as a modifier rather than the start of an element name in `unpack()`, so use a repeater or rename the output key when needed.

PHP 8.6 and later:

```php
<?php

declare(strict_types=1);

// Explicit big-endian and little-endian 32-bit integers.
echo bin2hex(pack('l>', 1)), ' ', bin2hex(pack('l<', 1)), "\n"; // 00000001 01000000
```

PHP 8.5 and earlier:

```php
<?php

declare(strict_types=1);

// Explicit byte-order codes.
echo bin2hex(pack('N', 1)), "\n"; // 00000001
```

```php
<?php

declare(strict_types=1);

$handler = static function (int $signal): void {
    // Handle shutdown.
};

if (!function_exists('pcntl_signal')) {
    throw new \RuntimeException('Signal handling is unavailable.');
}

if (!pcntl_signal(SIGTERM, $handler)) {
    throw new \RuntimeException('Cannot install the signal handler.');
}
```

## Testing portable code

- Inject capability checks and test both outcomes. The example in `## Required and optional capabilities` passes a fake check that reports `proc_open` as unavailable; test the exception or fallback path alongside the available path.
- For code that branches on OS behavior, run tests on every operating system family the project supports. Example: if Windows is supported, run the path and process tests on Windows as well as Linux. Do not claim support for an untested platform; mark unsupported platforms explicitly.
- Test the declared PHP versions through `references/ci.md`.

## Common mistakes

| Mistake                                            | Fix                                                                                                                           |
| -------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| Branching on an OS name to infer a capability      | Check the specific function, class, constant, or extension.                                                                   |
| Checking `extension_loaded()` only                 | Check the specific symbol used by the code; `extension_loaded()` is coarse.                                                   |
| Treating `function_exists()` as proof of usability | Handle configuration or compile-time failure at the call boundary.                                                            |
| Hardcoding a temporary directory                   | Follow `references/security.md` for temporary-file handling.                                                                  |
| Hardcoding a filesystem separator                  | Build filesystem paths with `DIRECTORY_SEPARATOR` and path lists with `PATH_SEPARATOR`.                                       |
| Using `PHP_EOL` in wire formats                    | Use the explicit line ending required by the protocol or format.                                                              |
| Calling `pcntl_*` or `posix_*` without a guard     | Guard the function and provide a fallback or clear failure.                                                                   |
| Falling back to weaker validation or cryptography  | Preserve security or fail. See `references/security.md`.                                                                      |
| Assuming 64-bit integers                           | Check `PHP_INT_SIZE` or `PHP_INT_MAX` and use fixed-width formats. See `references/pitfalls.md` and `references/encoding.md`. |
