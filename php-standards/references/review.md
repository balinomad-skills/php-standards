# Code Review

When reviewing PHP code, work through these categories in order. Flag every finding with severity: **blocker**, **major**, or **minor**.

## 1. Correctness

- Does the code do what it claims?
- Are there off-by-one errors, incorrect comparisons (`==` vs `===`; see `SKILL.md`), or mishandled edge cases (empty array, null, zero, negative numbers)?
- Are all code paths covered (early returns, exception branches)?
- Are deprecated, soft-deprecated, removed, or no-op APIs used for the declared PHP version? Flag them and recommend the replacement (see `SKILL.md` and `references/pitfalls.md`).
- Is mutable shared state modified safely?

## 2. Security (blockers)

Check every item in `references/security.md`, including symmetric encryption and key management, temporary files, and file and directory permissions. Flag security violations as blockers. Common issues include:

- User input interpolated into SQL queries, including raw ORM queries (SQL injection).
- Unescaped output in HTML or script contexts (XSS).
- Missing CSRF protection on state-mutating requests that use session cookies.
- Credentials or secrets committed to VCS.
- Weak or missing password hashing, including MD5, SHA-1, and reversible encryption.
- `eval()` in application code, or shell execution with unvalidated user input.
- Uploads without content-based MIME validation, server-generated filenames, or execution protection.
- Path traversal via user-supplied file paths.

## 3. Type safety

See `SKILL.md` for always-on rules and `references/types.md` for type rules.

- Is `declare(strict_types=1)` present?
- Do all function and method signatures have parameter and return types?
- Do nullable types use `?T` for a single type, and is `null` last in unions?
- Are `===` and `!==` used instead of `==` and `!=` unless type coercion is intentional and documented (see `SKILL.md`)?
- Are enums used where a fixed set of values is expected?

## 4. Error handling

See `references/error-handling.md`. Common issues:

- Swallowed exceptions (`catch (\Throwable $e) {}` with an empty body that neither logs nor rethrows).
- Original exception dropped when wrapping or rethrowing a new exception instead of passing it as `$previous`.
- Logging _and_ rethrowing (causes duplicate log entries).
- Using `null` to signal an error when absence is not a normal outcome and an exception is more appropriate.
- Missing `finally` for cleanup code that must always run.
- Error suppression with `@`.

## 5. Naming

See `references/naming.md` and the active framework file. Common issues:

- Generic names (`$data`, `$info`, `$result`, `$temp`) unless the variable genuinely has no more specific meaning.
- Underscore prefix used to signal protected or private visibility on properties, constants, or methods (`$_name`, `$__name`; see `references/style.md`).
- Interface named `FooInterface` in a non-Symfony project, or missing the suffix in a Symfony project (see `references/frameworks/symfony.md`).
- Boolean-returning methods or properties not prefixed with `is`, `has`, `can`, `should`, or `needs`.
- Mismatch between file name and class name (see `references/project-structure.md`).
- Model naming that conflicts with the active framework file (Laravel uses singular PascalCase names such as `User`; see `references/frameworks/laravel.md` and `references/frameworks/codeigniter.md`).

## 6. Design

- Does each class have a single, clear responsibility (SRP)?
- Is there unnecessary coupling between layers (e.g. domain imports HTTP; see `references/project-structure.md`)?
- Is logic duplicated across methods or classes?
- Are constructor arguments injected (DI) rather than instantiated inside the class (`new` inside business logic)?
- Are `static` calls to non-trivial logic making the code untestable?
- Is the Law of Demeter violated (`$a->getB()->getC()->doSomething()`)?
- **Laravel** (see `references/frameworks/laravel.md`): is business logic in controllers instead of Services? Are model factories used in tests? Is `$guarded = []` set on any model?
- **Symfony** (see `references/frameworks/symfony.md`): are services accessed via `$container->get()` instead of constructor injection? Are voters used for access control?
- **CodeIgniter** (see `references/frameworks/codeigniter.md`): is business logic in controllers or models instead of Services? Are `$allowedFields` set and non-empty on every model?

## 7. PSR-1 / PSR-12 / PER style

See `references/style.md`.

- Is `declare(strict_types=1)` present after the opening tag and optional file-level docblock?
- Is the closing `?>` omitted?
- Does the indentation follow `references/style.md`, with no mixed indentation in one file?
- Are there lines over the 120-character soft limit?
- Is visibility declared on all constants, properties, and methods?
- Are `abstract`/`final` before visibility, and `static` after?
- Is there more than one statement per line?
- Is `var` used to declare properties?

## 8. Testing

See `references/testing.md`.

- Do new public methods and significant logic paths have tests with meaningful assertions, supporting the coverage target in `references/testing.md`?
- Do tests follow AAA and test one concept each?
- Are there `assertEquals` calls where `assertSame` is needed?
- Are PHPUnit data providers `public static`?
- Are mocks limited to owned interfaces, with stubs preferred where return values suffice, and do expectations check only relevant interactions?

## 9. Performance

See `references/performance.md`. Flag as major/minor based on expected impact:

- N+1 query patterns (missing eager loading).
- Unbounded queries that load entire tables or result sets without pagination or chunking.
- Missing indexes on columns used in `WHERE`, `JOIN`, or `ORDER BY` clauses.
- Synchronous calls to slow operations (external APIs, email, PDF generation) in the HTTP request cycle.
- Large in-memory arrays that could be generators.

## 10. Documentation

See `references/phpdoc.md`.

- Are public API contracts (interfaces, public methods) documented with PHPDoc when the signature alone is insufficient?
- Is complex business logic explained with inline comments (not _what_ but _why_)?
- Is dead code or commented-out code present? Remove it; VCS preserves history.

## Review comment phrasing

Be specific and constructive. Reference the relevant rule:

- **Blocker**: "SQL injection: user input is interpolated directly into the query (see `references/security.md`). Use a parameterized query with bound values."
- **Major**: "The original exception is dropped when wrapping a new exception (see `references/error-handling.md`). Pass it as `$previous`, for example `previous: $e`, to preserve the stack trace."
- **Minor**: "Boolean-returning method should use a boolean prefix such as `is` (see `references/naming.md`)."

Never just say "fix this" without explaining what to change and why.
