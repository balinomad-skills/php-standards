# Security

For framework-specific security APIs and configuration, see the active framework file.

## SQL injection

For connection, transaction, and NULL handling, see `references/database.md`.

Never construct queries by concatenating user input. Use parameterized queries via PDO or a query builder that produces parameterized SQL. Never trust that an ORM protects raw SQL: raw SQL requires the same bound-parameter pattern:

```php
// BAD: SQL injection vulnerability
$pdo->query("SELECT * FROM users WHERE email = '{$email}'");

// GOOD: parameterized
$stmt = $pdo->prepare('SELECT * FROM users WHERE email = :email');
$stmt->execute(['email' => $email]);
```

## Cross-site scripting (XSS)

Escape all output destined for HTML. Never echo raw user data. Use an auto-escaping template engine for HTML templates. When a template engine does not auto-escape, escape every variable explicitly:

```php
// BAD
echo $_GET['name'];

// GOOD: escape for HTML context
echo htmlspecialchars($_GET['name'], ENT_QUOTES | ENT_SUBSTITUTE, 'UTF-8');
```

```php
<p><?= htmlspecialchars($user->name, ENT_QUOTES | ENT_SUBSTITUTE, 'UTF-8') ?></p>
```

## Cross-site request forgery (CSRF)

All state-mutating requests (POST, PUT, PATCH, DELETE) that use session cookies MUST be protected by a CSRF token. Always enable CSRF protection. Do not disable CSRF protection for convenience. Use separate stateless API routes with token authentication for API clients.

For example, include the server-issued CSRF token in a hidden form field or request header, and reject the request when the submitted token does not match the token bound to the session.

## Input validation and sanitization

Validate before trusting any external input (HTTP parameters, headers, body, environment variables, uploaded files):

```php
// GOOD: validate type, format, and range before use
$errors = [];

$email = filter_var($input['email'] ?? '', FILTER_VALIDATE_EMAIL);
if ($email === false) {
    $errors['email'] = 'Invalid email address.';
}

$age = filter_var($input['age'] ?? '', FILTER_VALIDATE_INT, [
    'options' => ['min_range' => 18, 'max_range' => 120],
]);
if ($age === false) {
    $errors['age'] = 'Age must be between 18 and 120.';
}

$password = $input['password'] ?? '';
if (strlen($password) < 12) {
    $errors['password'] = 'Password must be at least 12 characters.';
}

if ($errors !== []) {
    throw new \InvalidArgumentException('Invalid input.');
}
```

For reusable or framework-specific rule sets, use the active framework's validation layer or a validation library.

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

## Symmetric encryption and key management

Use authenticated encryption with associated data (AEAD). Never use ECB, CBC without a separate MAC, or any unauthenticated mode. Do not implement your own encryption scheme.

Prefer the Sodium extension when it is loaded. XChaCha20-Poly1305 is the preferred AEAD mode, with a 32-byte key and a 24-byte random nonce. Generate nonces with `random_bytes()` as described in `## Cryptographic randomness`:

```php
function encryptSecret(string $plaintext, string $key, string $context): string
{
    $nonce = random_bytes(SODIUM_CRYPTO_AEAD_XCHACHA20POLY1305_IETF_NPUBBYTES);
    $ciphertext = sodium_crypto_aead_xchacha20poly1305_ietf_encrypt(
        $plaintext,
        $context,
        $nonce,
        $key
    );

    return $nonce . $ciphertext;
}

function decryptSecret(string $payload, string $key, string $context): string
{
    $nonceLength = SODIUM_CRYPTO_AEAD_XCHACHA20POLY1305_IETF_NPUBBYTES;
    if (strlen($payload) < $nonceLength + SODIUM_CRYPTO_AEAD_XCHACHA20POLY1305_IETF_ABYTES) {
        throw new \RuntimeException('Invalid ciphertext');
    }

    $nonce = substr($payload, 0, $nonceLength);
    $ciphertext = substr($payload, $nonceLength);
    $plaintext = sodium_crypto_aead_xchacha20poly1305_ietf_decrypt(
        $ciphertext,
        $context,
        $nonce,
        $key
    );

    if ($plaintext === false) {
        throw new \RuntimeException('Decryption failed');
    }

    return $plaintext;
}
```

Check that the required Sodium function exists before using it. Example: `function_exists('sodium_crypto_aead_xchacha20poly1305_ietf_encrypt')`. The extension is bundled since PHP 7.2, but it can be compiled out. For capability-detection rules, see `references/portability.md`.

When Sodium is unavailable or AES-GCM interoperability is required, use OpenSSL AES-256-GCM with a 32-byte key, a 12-byte random IV, and a 16-byte authentication tag. Verify that the cipher is available, store the IV and tag with the ciphertext, pass the same AAD on decrypt, and check for `false`:

```php
$cipher = 'aes-256-gcm';
if (!in_array($cipher, openssl_get_cipher_methods(), true)) {
    throw new \RuntimeException('AES-256-GCM is not available');
}

// $key is a 32-byte key loaded from secret storage
$iv = random_bytes(openssl_cipher_iv_length($cipher));
$tag = '';
$ciphertext = openssl_encrypt(
    $plaintext,
    $cipher,
    $key,
    OPENSSL_RAW_DATA,
    $iv,
    $tag,
    $context,
    16
);
if ($ciphertext === false) {
    throw new \RuntimeException('Encryption failed');
}

$plaintext = openssl_decrypt(
    $ciphertext,
    $cipher,
    $key,
    OPENSSL_RAW_DATA,
    $iv,
    $tag,
    $context
);
if ($plaintext === false) {
    throw new \RuntimeException('Decryption failed');
}
```

Load a key from the environment and decode it to the expected binary length:

```php
$encodedKey = $_ENV['ENCRYPTION_KEY']
    ?? throw new \RuntimeException('ENCRYPTION_KEY is not set');
$key = base64_decode($encodedKey, true);
if ($key === false || strlen($key) !== SODIUM_CRYPTO_AEAD_XCHACHA20POLY1305_IETF_KEYBYTES) {
    throw new \RuntimeException('Invalid ENCRYPTION_KEY');
}
```

- Generate keys with `random_bytes(32)` or `sodium_crypto_aead_xchacha20poly1305_ietf_keygen()`. Never hardcode keys or commit them to VCS. See `## Secrets management` for secret storage.
- Use a separate key for each environment and purpose. Derive subkeys with `sodium_crypto_kdf_derive_from_key()` or `hash_hkdf()` instead of reusing one key across unrelated data.
- Never use a password directly as an encryption key. `openssl_encrypt()` does not derive a key from its passphrase argument; it pads or truncates it. Derive a key from a password with `sodium_crypto_pwhash()` or use a random key stored in a secrets manager.
- Generate a new random nonce or IV for every message. Never reuse a nonce with the same key, and never use a static or message-derived nonce.
- Bind ciphertext to its context with AAD, such as a tenant, user, or record ID. Store the format version, cipher, and key ID with the ciphertext so keys can be rotated.
- Rotate keys by keeping the old key for decryption until existing ciphertext is re-encrypted under the new key.
- Fail closed when authentication fails. Do not return partial plaintext, and never log plaintext or keys.
- When `sodium_memzero()` is available, call it on key variables after use; treat it as best-effort because PHP may retain copies.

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
$uploadRoot = getenv('UPLOAD_DIR') ?: dirname(__DIR__) . '/storage/uploads';
$destination = $uploadRoot . '/' . bin2hex(random_bytes(20));
move_uploaded_file($_FILES['upload']['tmp_name'], $destination);
```

- Always generate a random server-side filename.
- Never allow the web server to execute uploaded files (e.g. block `.php` in upload directories at the web server level).

## Path traversal

Never use raw user input in file paths:

```php
// BAD: user can pass "../../etc/passwd"
$file = dirname(__DIR__) . '/storage/files/' . ($_GET['file'] ?? '');

// GOOD: resolve and verify it stays inside the allowed root
$base = realpath(dirname(__DIR__) . '/storage/files');
$path = realpath($base . DIRECTORY_SEPARATOR . basename($_GET['file'] ?? ''));
if (
    $base === false
    || $path === false
    || ($path !== $base && !str_starts_with($path, $base . DIRECTORY_SEPARATOR))
) {
    throw new \RuntimeException('Invalid file path');
}
```

## Temporary files

Create temporary files with PHP's secure temporary-file functions. Never build a temporary path from predictable values such as `time()`, `uniqid()`, `mt_rand()`, a process ID, or user input. A predictable path is a race condition and can be exploited through symlink or file-replacement attacks.

Use `tmpfile()` when the file can stay open as a handle and the system temporary directory is acceptable. It creates a unique file and removes it when the handle is closed or the script ends normally:

```php
$handle = tmpfile();
if ($handle === false) {
    throw new \RuntimeException('Cannot create temporary file');
}

try {
    fwrite($handle, $data);
    rewind($handle);
    // read from or pass $handle
} finally {
    fclose($handle); // removes the file
}
```

Use `tempnam()` when you need a filesystem path. On POSIX systems, it creates a unique file with owner-only permissions (`0600`). On Windows, access control depends on NTFS ACLs. It does not remove the file automatically:

```php
$path = tempnam(sys_get_temp_dir(), 'report_');
if ($path === false) {
    throw new \RuntimeException('Cannot create temporary file');
}

try {
    file_put_contents($path, $data);
    // use $path
} finally {
    if (is_file($path)) {
        unlink($path);
    }
}
```

- Use `sys_get_temp_dir()` instead of hardcoding `/tmp`.
- `tempnam()` falls back to the system temporary directory with a notice if the requested directory is missing or not writable. On POSIX systems, for sensitive data, create a private directory with mode `0700` outside the document root and pass that directory to `tempnam()`. On Windows, use an ACL-restricted directory instead.
- `tmpfile()` always uses the system temporary directory. For sensitive data or a shared system temporary directory, use `tempnam()` in a private `0700` directory on POSIX systems or an ACL-restricted directory on Windows.
- On POSIX systems, create temporary directories with a name from `random_bytes()` and mode `0700`, check that creation succeeded, and remove them recursively in `finally`.
- Keep temporary files outside the document root and never expose them through a web server.
- Clean up temporary files in `finally`, not only in a shutdown function. `tmpfile()` may leave a file behind if the script terminates unexpectedly.
- Set restrictive permissions immediately if a temporary file will hold sensitive data. Creating the file inside a private `0700` directory avoids the race between file creation and a later `chmod()`. See `## File and directory permissions` for mode guidance.

## File and directory permissions

Apply least privilege. On POSIX systems such as Linux, macOS, and BSD, use the narrowest permissions that still let the application work:

| Path type                                     | Mode                                   |
| --------------------------------------------- | -------------------------------------- |
| Private files, secrets, keys, private uploads | `0600`                                 |
| Public non-executable files                   | `0644`                                 |
| Public directories                            | `0755`                                 |
| Private directories                           | `0700`                                 |
| Executable scripts                            | `0755` only when execution is required |

Pass `chmod()` an octal literal with a leading zero, such as `0600` or `0755`. A value such as `600` is decimal and produces a different mode. Check the return value and handle failure:

```php
if (!chmod($path, 0600)) {
    throw new \RuntimeException('Cannot set file permissions');
}
```

- Never use `0777` or make application files or directories world-writable.
- New files and directories inherit the process umask. Set a restrictive umask for the application, such as `0022`, or `0077` for private data. `umask()` is process-wide; when PHP runs as a server module it is restored at the end of each request, but long-running workers must restore the previous umask in a `finally` block.
- `mkdir()` applies the process umask to its mode argument. Do not rely on a broad mode such as `0777` to make a directory writable; set ownership and a restrictive mode instead.
- If permission errors occur, fix file ownership or group membership instead of granting world access. Do not run the web server as root.
- On POSIX systems, octal modes, `chmod()`, and `umask()` control access. ACLs may grant additional access on Linux and macOS; review ACLs when auditing permissions.
- On Windows, PHP mode bits are not equivalent to NTFS ACLs. `mkdir()` ignores its mode argument, `chmod()` has limited effect, and `umask()` does not replace ACLs. Use NTFS ACLs, service accounts, and inherited permissions, and verify effective access with Windows ACL tools.
- For upload execution restrictions, follow `## File upload security`.

## Secrets management

For configuration loading, precedence, validation, and redaction, see `references/configuration.md`.

- Never commit secrets (API keys, database passwords, JWT secrets) to VCS.
- Store in environment variables or a secrets manager (AWS Secrets Manager, HashiCorp Vault, Doppler).

```php
// GOOD: read from environment
$secret = $_ENV['PAYMENT_API_KEY']
    ?? throw new \RuntimeException('PAYMENT_API_KEY is not set');
```

- Never log passwords, tokens, or PII. Mask sensitive fields explicitly.

## HTTP security headers

Set security headers at the web-server or middleware level.

```text
Content-Security-Policy: default-src 'self'
X-Frame-Options: DENY
X-Content-Type-Options: nosniff
Referrer-Policy: strict-origin-when-cross-origin
Strict-Transport-Security: max-age=63072000; includeSubDomains; preload
Permissions-Policy: geolocation=(), microphone=(), camera=()
```

## Outbound HTTP requests

For outbound HTTP client TLS verification, redirect handling, SSRF protection, and retry rules, see `references/http-clients.md`.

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
// Whitelist allowed keys before hydrating a model.
$allowed = array_intersect_key($requestData, array_flip(['name', 'email', 'bio']));
```

## Dependency vulnerabilities

Audit locked dependencies with `composer audit` and remediate reported vulnerabilities before release. Keep dependencies updated. Use Dependabot or Renovate for automated dependency-update pull requests; see `references/ci.md` for CI workflow execution and `references/toolchain.md` for the command reference. For package selection and abandoned-package handling, see `references/packages.md`.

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
