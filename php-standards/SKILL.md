---
name: php-standards
description: |
    Triggers on all PHP coding tasks: writing, reviewing, debugging, and improving PHP code. Applies PHP coding standards and review rules to PHP source code, project layout, dependencies, testing, and tooling. Also triggers when .php files, composer.json, or composer.lock are present. Keywords: PHP, Laravel, Symfony, CodeIgniter, Composer, PSR, PHPUnit, artisan, strict_types, Packagist. Does not apply to general web-development questions that mention PHP incidentally. Does not apply to non-PHP code in a mixed-language project, where the matching language skill applies when available. Does not apply to generic CI/CD, security, or dependency questions that do not involve PHP or a PHP project.
license: MIT
metadata:
    version: 1.0.0
    updated: "2026-12-26"
    php_reviewed: 8.6.1
---

# PHP Standards

## Scope

This skill covers PHP source code only. PHP minimum version default: **8.3** (unless the project specifies otherwise). For new projects, recommend PHP 8.5, with PHP 8.6 acceptable when dependencies support it; 8.3 remains the supported floor. For documentation formatting, follow the repository's Markdown conventions. For architecture decisions that span languages, apply this skill only to the PHP components.

Coverage baseline: PHP 8.3 through PHP 8.6, reviewed against PHP 8.6.1 (released 2026-12-17).

## Behavior (always applies)

- Skip PHP basics unless asked.
- If a request can be answered correctly without clarification, answer it. Ask only when the missing information affects correctness, behavior, or API design. When you must ask:
    1. State the blocking question(s) explicitly.
    2. Explain briefly why it matters and what it affects.
    3. List options with trade-offs and a recommended default.

Wait for confirmation before applying any assumption-driven change.

## Session-start protocol

Run once at the start of any session where `.php` files, `composer.json`, or `composer.lock` are present.

1. **Detect PHP version**: check in order:

    | Source          | What to read                                    |
    | --------------- | ----------------------------------------------- |
    | `composer.json` | `require.php` constraint (e.g. `"php": "^8.1"`) |
    | `.php-version`  | raw version string (e.g. `8.3`)                 |
    | Conversation    | explicit statement by the user                  |

    Announce the detected version:

    > `composer.json`: PHP ^8.1 detected.

    If no signal is found, propose the default PHP 8.3 baseline and ask for explicit user acceptance before proceeding:

    > No PHP version signal found in the provided files. May I use PHP 8.3 as the project baseline?

    If the detected version is below 8.1, announce the unsupported version and stop:

    > PHP 8.0 is below the minimum supported version (8.1). This skill does not support this version. Declare PHP 8.1 or newer to continue.

    Stop code generation. Do not present PHP 8.1 syntax as valid for the project. Wait for the user to declare a supported version before continuing.

    Once a supported version is declared or accepted, keep it fixed for the session. Do not ask again to re-confirm the version. If a project declares PHP 8.1 or 8.2, warn the user. State that the declared version is end of life or near end of life. Use only code compatible with the fixed PHP version in the main answer.

    When a compatible solution exists and a newer feature improves the code, you may show it in a separate block. Annotate the block with the required version. Put code incompatible with the fixed PHP version only in that separate block. If the user marks the version as strict or declines a newer feature suggestion, do not suggest newer features again.

    If existing code, a dependency, or a user request is incompatible with the fixed PHP version, report the incompatibility. Stop code generation. Present two options with trade-offs and a recommended default. The options are to change the PHP version or replace the incompatible code. Before changing the version, check existing code for compatibility. Wait for the user to decide before continuing.

2. **Detect framework**: scan `composer.json` `require` and `require-dev`, look for framework-specific files, and check the conversation for an explicit framework statement:

    | Signal                                       | Framework                                                                                                |
    | -------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
    | `laravel/framework` in `require`             | Laravel                                                                                                  |
    | `artisan` file at project root               | Laravel                                                                                                  |
    | `symfony/framework-bundle` in `require`      | Symfony                                                                                                  |
    | `codeigniter4/framework` in `require`        | CodeIgniter 4                                                                                            |
    | `codeigniter/framework` in `require`         | CodeIgniter 3 (legacy)                                                                                   |
    | Explicit framework statement in conversation | Named framework, including Laravel, Symfony, CodeIgniter 4, CodeIgniter 3 (legacy), or another framework |
    | None of the above                            | Framework-agnostic                                                                                       |

    Use an explicit conversation statement when the project files do not identify a framework. If project files and the conversation disagree, report both and ask which framework applies before proceeding.

    Announce the result and load the framework file for the session:

    > Framework: Laravel detected. Loading Laravel conventions.
    > Framework: Symfony detected. Loading Symfony conventions.
    > Framework: CodeIgniter 4 detected. Loading CodeIgniter conventions.
    > Framework: None detected; applying framework-agnostic patterns.

    If the signal is ambiguous or absent and the framework matters for the task, **ask the user**:

    > Could not determine the framework from the provided files. Are you using
    > Laravel, Symfony, CodeIgniter, another framework, or none?

    If the result is framework-agnostic or another framework with no framework file, skip steps 4 and 5.

3. **Load framework reference**: after step 2, load and keep active for the entire session:

    | Framework    | Load                                            |
    | ------------ | ----------------------------------------------- |
    | Laravel      | `references/frameworks/laravel.md`              |
    | Symfony      | `references/frameworks/symfony.md`              |
    | CodeIgniter  | `references/frameworks/codeigniter.md`          |
    | Other / none | (no framework file; apply universal rules only) |

    A framework file extends the universal reference files. When a conflict occurs, the framework file takes precedence only for naming, layout, and framework API conventions. A framework file never overrides the security rules in `references/security.md`. A framework file never overrides the always-on rules in `## Rules that always apply`.

4. **Detect framework version**: for the active framework file, check in order:

    | Source          | What to read                                                                                                                     |
    | --------------- | -------------------------------------------------------------------------------------------------------------------------------- |
    | `composer.lock` | exact installed version of `laravel/framework`, `symfony/framework-bundle`, `codeigniter4/framework`, or `codeigniter/framework` |
    | `composer.json` | `require` or `require-dev` constraint for the same package                                                                       |
    | Conversation    | explicit statement by the user                                                                                                   |

    Announce the detected version and source:

    > `composer.lock`: Laravel 13.x installed.

    > `composer.json`: Symfony ^7.4 constraint detected.

    If `composer.lock` and `composer.json` disagree, report both and ask which applies before proceeding. If the constraint spans multiple versions with different compatibility, ask the user to declare the target version.

    If no framework version signal is found, propose the baseline from the active framework file. Ask for explicit user acceptance before proceeding:

    > No Laravel version signal found in the provided files. May I use Laravel 13 as the project baseline?

    If the active framework file marks the detected framework version as unsupported or end of life, report the status. Stop code generation until the user declares a supported version. An override-eligible version proceeds with the warning defined in the active framework file.

    Once the framework version is declared or accepted, keep it fixed for the session. Do not ask again to re-confirm it. Use only framework APIs and conventions compatible with the fixed framework version in the main answer.

5. **Check framework and PHP compatibility**: compare the fixed PHP version from step 1 with the fixed framework version from step 4. Use the `Version policy` table in the active framework file.

    If the pair is compatible, continue.

    If the pair is incompatible, report the exact mismatch and name the component that is behind. Stop code generation. Present at least two options with trade-offs and a recommended default. Wait for the user to decide before continuing.

    - **PHP is behind**: the fixed PHP version is below the minimum PHP version that the framework supports. Preferred: raise PHP to a compatible supported version. Use at least the framework minimum and preferably the skill PHP baseline or higher. Alternative: lower the framework to a supported or override-eligible version that matches the fixed PHP version.
    - **Framework is behind**: the fixed PHP version is above the PHP range that the framework supports. Preferred: raise the framework to a supported version that accepts the fixed PHP version. Alternative: lower PHP to a supported or override-eligible version that matches the fixed framework version.
    - **No single-component change works**: present a compatible multi-component option, such as raising both components or replacing the framework. Do not offer an end-of-life or unsupported version as a valid target.

    Example:

    > PHP 8.2 is behind Laravel 13, which requires PHP 8.3 or newer. Preferred: raise PHP to PHP 8.3 or newer. Alternative: use Laravel 12 with PHP 8.2 and accept the security-only warning. Which option do you want?

    Before changing either version, check existing code and dependencies for compatibility. Do not silently change either version. After the user decides, update the fixed version or versions for the session and recheck compatibility.

    If Composer constraints allow the pair but the framework does not document or verify it, report the pair as unverified. Present a compatible supported pair as the recommended default. Do not proceed on the unverified pair without explicit user acceptance. If the user accepts the unverified pair, record the acceptance and continue. Otherwise apply the decision protocol for an incompatible pair.

6. **Proceed**: no further confirmation required unless the task involves a PHP or framework version upgrade or a breaking change.

## Continuation Protocol

If the session was interrupted or the user sends "continue":

1. Re-read this SKILL.md before doing anything else.
2. Re-read any reference files that were active at the point of interruption.
3. Restate the fixed PHP version, the fixed framework version if any, and the compatibility result before resuming.
4. State which step you are resuming from before executing it.

## Reference files: load based on task

**Framework files**: loaded session-wide in step 3 of the session-start protocol above, not per task. They stay active for the entire session:

| Framework detected | Session file                           |
| ------------------ | -------------------------------------- |
| Laravel            | `references/frameworks/laravel.md`     |
| Symfony            | `references/frameworks/symfony.md`     |
| CodeIgniter        | `references/frameworks/codeigniter.md` |
| Other / none       | (no file; universal rules apply)       |

**Foundation**: load for every coding task (writing, reviewing, debugging):

| Task                               | Read                                           |
| ---------------------------------- | ---------------------------------------------- |
| Any coding task (default baseline) | `references/style.md` + `references/naming.md` |

**Topic files**: load _in addition to_ the foundation when the primary focus matches:

| Primary focus                                                                                                                                                                                                                          | Also load                                         |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------- |
| Reviewing or improving existing code                                                                                                                                                                                                   | `references/review.md` + `references/pitfalls.md` |
| Error handling, exceptions, custom error types                                                                                                                                                                                         | `references/error-handling.md`                    |
| Security, input validation, SQL, XSS, CSRF, auth, cryptography, temporary files, file permissions                                                                                                                                      | `references/security.md`                          |
| Types, strict_types, union/intersection/DNF, enums                                                                                                                                                                                     | `references/types.md`                             |
| New project or package layout, PSR-4, composer.json structure                                                                                                                                                                          | `references/project-structure.md`                 |
| Packages, dependencies, Packagist, Composer package selection                                                                                                                                                                          | `references/packages.md`                          |
| Configuration management, environment variables, config validation, config-object redaction                                                                                                                                            | `references/configuration.md`                     |
| Runtime portability for non-security capabilities, OS-specific APIs, platform differences, architecture, fallbacks, and supported-platform tests (see `references/security.md` for cryptography, temporary files, and permissions)     | `references/portability.md`                       |
| CLI application structure and process behavior: argument parsing, exit codes, standard streams, signal-driven shutdown, and testable command entrypoints (for signal availability and platform guards see `references/portability.md`) | `references/cli-applications.md`                  |
| Database access, PDO, transactions, NULL handling, migrations                                                                                                                                                                          | `references/database.md`                          |
| HTTP clients, outbound HTTP, timeouts, TLS verification, redirects, SSRF, retries, PSR-18, PSR-7                                                                                                                                       | `references/http-clients.md`                      |
| JSON, JSON encoding and decoding, JSON_THROW_ON_ERROR, JsonException, JSON_BIGINT_AS_STRING, JsonSerializable, UTF-8, character encoding, NDJSON                                                                                       | `references/encoding.md`                          |
| Performance, OPcache, caching, profiling                                                                                                                                                                                               | `references/performance.md`                       |
| Structured logging, PSR-3, Monolog, log context, correlation IDs, metrics, tracing, OpenTelemetry                                                                                                                                      | `references/observability.md`                     |
| Tests, PHPUnit, mocking, data providers                                                                                                                                                                                                | `references/testing.md`                           |
| Tooling, linting, static analysis, PHPStan, CS Fixer                                                                                                                                                                                   | `references/toolchain.md`                         |
| CI/CD, CI pipelines, GitHub Actions, pre-commit hooks, Dependabot                                                                                                                                                                      | `references/ci.md`                                |
| PHPDoc tags, DocBlocks, generics, array shapes, @template                                                                                                                                                                              | `references/phpdoc.md`                            |

**Non-code questions**: when no code is involved, do not load the foundation. Load only the reference file whose topic matches the question. Load no file when no topic matches or the question needs no reference.

Load only what the task requires. Never pre-load all files.

## Rules that always apply

- Always include `declare(strict_types=1);` at the top of every PHP file.
- All class, function, and method signatures MUST carry type declarations.
- Never use `var` to declare properties; always declare explicit visibility.
- Never suppress errors with `@`. Fix root causes.
- No `eval()` in application code.
- Use `===` (strict equality) instead of `==` unless type coercion is intentional and documented.
- Do not use deprecated, soft-deprecated, removed, or no-op APIs for the declared PHP version in new or changed code. Flag existing usage and recommend the replacement (see `references/pitfalls.md` and `references/toolchain.md`).
- Omit the closing `?>` tag from pure-PHP files.
- Follow the formatting rules in `references/style.md`. Never produce unformatted output.
