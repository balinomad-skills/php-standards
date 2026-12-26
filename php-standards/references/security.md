# Security

## SQL injection

Never construct queries by concatenating user input. Use parameterized queries via PDO or a query builder that produces parameterized SQL:

```php
// BAD: SQL injection vulnerability
$pdo->query("SELECT * FROM users WHERE email = '{$email}'");

// GOOD: parameterized
$stmt = $pdo->prepare('SELECT * FROM users WHERE email = :email');
$stmt->execute(['email' => $email]);

// GOOD: Eloquent (Laravel), Doctrine, etc. use bindings internally
User::where('email', $email)->first();
```

Never trust that an ORM will protect you if you drop to raw SQL; use `DB::select` with bindings:

```php
// BAD
DB::select("SELECT * FROM users WHERE id = {$id}");

// GOOD
DB::select('SELECT * FROM users WHERE id = ?', [$id]);
```

## Cross-site scripting (XSS)

Escape all output destined for HTML. Never echo raw user data:

```php
// BAD
echo $_GET['name'];

// GOOD: escape for HTML context
echo htmlspecialchars($_GET['name'], ENT_QUOTES | ENT_SUBSTITUTE, 'UTF-8');
```

In template engines (Blade, Twig), use their auto-escaping syntax:

```blade
{{ $user->name }}      {{-- safe: escaped --}}
{!! $html !!}          {{-- unsafe: only use for trusted HTML --}}
```

## Cross-site request forgery (CSRF)

All state-mutating requests (POST, PUT, PATCH, DELETE) that use session cookies MUST be protected by a CSRF token. Laravel and Symfony provide middleware; CodeIgniter 4 provides filters. Always enable CSRF protection. Do not disable CSRF protection for convenience. Use separate stateless API routes with token authentication for API clients.

## Input validation and sanitization

Validate before trusting any external input (HTTP parameters, headers, body, environment variables, uploaded files):

```php
// GOOD: validate length, type, format before use
$email = filter_var($input['email'] ?? '', FILTER_VALIDATE_EMAIL);
if ($email === false) {
    throw new \InvalidArgumentException('Invalid email');
}

// Use a validation library for complex rules
$validator = Validator::make($request->all(), [
    'email'    => ['required', 'email', 'max:255'],
    'password' => ['required', 'min:12'],
]);
```

Never rely solely on client-side validation.

## Password hashing

Use `password_hash()` with `PASSWORD_BCRYPT` or `PASSWORD_ARGON2ID`. `PASSWORD_ARGON2ID` requires a PHP build with Argon2 support. Check `defined('PASSWORD_ARGON2ID')` and fall back to `PASSWORD_DEFAULT` or `PASSWORD_BCRYPT` when it is unavailable. Never use MD5, SHA-1, or any reversible encryption for passwords:

```php
// GOOD
$algorithm = defined('PASSWORD_ARGON2ID') ? PASSWORD_ARGON2ID : PASSWORD_DEFAULT;
$hash = password_hash($plaintext, $algorithm);
if (!password_verify($plaintext, $hash)) {
    throw new AuthenticationException('Invalid credentials');
}

// BAD: MD5 / SHA1 are broken for passwords
$hash = md5($plaintext);
```

Automatically upgrade hashes when the algorithm changes:

```php
$algorithm = defined('PASSWORD_ARGON2ID') ? PASSWORD_ARGON2ID : PASSWORD_DEFAULT;
if (password_needs_rehash($hash, $algorithm)) {
    $hash = password_hash($plaintext, $algorithm);
    $user->updateHash($hash);
}
```

## Cryptographic randomness

Use `random_bytes()` or `random_int()` for any security-sensitive value (tokens, salts, nonces, session IDs, CSRF tokens). Never use `rand()` or `mt_rand()` for security:

```php
// GOOD
$token = bin2hex(random_bytes(32));
$code  = random_int(100000, 999999);

// BAD: predictable
$token = md5(uniqid());
$code  = rand(100000, 999999);
```

## File upload security

Validate file type by inspecting content (MIME sniffing), not the file extension or the `Content-Type` header (both are user-controlled):

```php
if ($_FILES['upload']['error'] !== UPLOAD_ERR_OK) {
    throw new \RuntimeException('Upload failed');
}

$finfo = new \finfo(FILEINFO_MIME_TYPE);
$mime  = $finfo->file($_FILES['upload']['tmp_name']);
if (!in_array($mime, ['image/jpeg', 'image/png', 'image/gif'], true)) {
    throw new \RuntimeException('Invalid file type');
}

// Store files outside the document root or use a CDN
$destination = storage_path('uploads/' . Str::random(40));
move_uploaded_file($_FILES['upload']['tmp_name'], $destination);
```

- Always generate a random server-side filename.
- Never allow the web server to execute uploaded files (e.g. block `.php` in upload directories at the web server level).

## Path traversal

Never use raw user input in file paths:

```php
// BAD: user can pass "../../etc/passwd"
$file = base_path($request->input('file'));

// GOOD: resolve and verify it stays inside the allowed root
$base = realpath(storage_path('files'));
$path = realpath($base . DIRECTORY_SEPARATOR . basename($request->input('file')));
if (
    $base === false
    || $path === false
    || ($path !== $base && !str_starts_with($path, $base . DIRECTORY_SEPARATOR))
) {
    throw new \RuntimeException('Invalid file path');
}
```

## Secrets management

- Never commit secrets (API keys, database passwords, JWT secrets) to VCS.
- Store in environment variables or a secrets manager (AWS Secrets Manager, HashiCorp Vault, Doppler).
- Use `.env` files locally and `.env.example` (no real values) in the repo.
- Exclude `.env` in `.gitignore`.

```php
// GOOD: read from environment
$secret = $_ENV['PAYMENT_API_KEY']
    ?? throw new \RuntimeException('PAYMENT_API_KEY is not set');
```

- Never log passwords, tokens, or PII. Mask sensitive fields explicitly.

## HTTP security headers

Set security headers at the web-server or middleware level:

```text
Content-Security-Policy: default-src 'self'
X-Frame-Options: DENY
X-Content-Type-Options: nosniff
Referrer-Policy: strict-origin-when-cross-origin
Strict-Transport-Security: max-age=63072000; includeSubDomains; preload
Permissions-Policy: geolocation=(), microphone=(), camera=()
```

In Laravel, add via middleware. In Symfony, configure `SecurityBundle`.

## Session security

```php
// Ensure sessions use secure settings
ini_set('session.cookie_httponly', '1');
ini_set('session.cookie_secure', '1');   // HTTPS only
ini_set('session.cookie_samesite', 'Lax');
ini_set('session.use_strict_mode', '1');

// Regenerate session ID after authentication
session_regenerate_id(true);
```

## Mass assignment protection

When hydrating models from request data, always whitelist:

```php
// BAD: any request key maps to a model attribute
$user->fill($request->all());

// GOOD: explicit whitelist
$user->fill($request->only(['name', 'email', 'bio']));
```

In Laravel 12 and 13, define mass-assignable attributes with `$fillable`; Laravel 13 also supports `#[Fillable]`. Never use `$guarded = []` or `#[Unguarded]`.

## Dependency vulnerabilities

Run `composer audit` in CI to detect known CVEs in dependencies:

```bash
composer audit
```

Keep dependencies updated. Use Dependabot or Renovate for automated PRs.

## eval() and code execution

Never use `eval()` in application code. Never use `preg_replace()` with the `/e` modifier (removed in PHP 7.0); use `preg_replace_callback()` instead. Never pass user input to `exec()`, `shell_exec()`, `passthru()`, or `system()` without exhaustive validation.

## XML and XXE

For untrusted XML, do not enable entity substitution. Omit `LIBXML_NOENT` and DTD flags:

```php
$dom = new \DOMDocument();
$dom->loadXML($xml, LIBXML_NONET);
```

`libxml_disable_entity_loader()` is deprecated since PHP 8.0 and does not prevent XXE when `LIBXML_NOENT` is set.

When entity substitution is required, block external entities. `LIBXML_NO_XXE` requires PHP 8.4 or later and libxml 2.13.0 or later, so check `defined('LIBXML_NO_XXE')` instead of the PHP version. `libxml_set_external_entity_loader()` changes process-wide libxml state:

```php
if (defined('LIBXML_NO_XXE')) {
    $flags = LIBXML_NONET | LIBXML_NOENT | LIBXML_NO_XXE;
} else {
    libxml_set_external_entity_loader(
        static function (?string $public, string $system, array $context): ?string {
            return null;
        }
    );
    $flags = LIBXML_NONET | LIBXML_NOENT;
}

$dom = new \DOMDocument();
$dom->loadXML($xml, $flags);
```

Prefer JSON over XML for external APIs.
