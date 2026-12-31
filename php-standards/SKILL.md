---
name: php-standards
description: |
    Triggers on all PHP coding tasks: writing, reviewing, debugging, and improving PHP code, and on requests to plan migration from PHP versions below 8.1. Applies PHP coding standards and review rules to PHP source code, project layout, dependencies, testing, and tooling. Also triggers when .php files, composer.json, or composer.lock are present. Keywords: PHP, Laravel, Symfony, CodeIgniter, Composer, PSR, PHPUnit, artisan, strict_types, Packagist. Does not apply to general web-development questions that mention PHP incidentally. Does not apply to non-PHP code in a mixed-language project, where the matching language skill applies when available. Does not apply to generic CI/CD, security, or dependency questions that do not involve PHP or a PHP project.
license: MIT
metadata:
    version: 1.0.0
    updated: "2026-12-26"
    php_reviewed: 8.6.1
---

# PHP Standards

## Scope

This skill covers PHP source code only. PHP default and compatibility floor: **8.3**. For new projects, recommend PHP 8.5, with PHP 8.6 acceptable when dependencies support it. Fully supported and verified: PHP 8.3 through 8.6. Override-eligible with end-of-life warning: PHP 8.1 and 8.2. Unsupported: PHP 8.0 and earlier. For documentation formatting, follow the repository's Markdown conventions. For architecture decisions that span languages, apply this skill only to the PHP components.

Coverage baseline: PHP 8.3 through PHP 8.6, reviewed against PHP 8.6.1 (released 2026-12-17).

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

    If the detected version is below 8.1, announce the unsupported version and stop. Include the detected version in place of the version shown in this sample:

    > PHP 7.4 is below the minimum supported version (8.1). This skill does not support this version. Declare PHP 8.1 or newer to continue.

    Stop code generation. Do not present PHP 8.1 syntax as valid for the project. Wait for the user to declare a supported version before continuing.

    If the user explicitly asks for migration help, give the following checklist without generating application code:

    1. Record the current PHP version, framework, and dependency versions.
    2. Choose a supported target version at or above the PHP 8.3 baseline.
    3. Follow the official PHP migration guide for each version step from the recorded version to the target; see `references/versions.md`.
    4. Upgrade the framework and dependencies alongside each PHP step so each intermediate combination is supported.
    5. Run static and runtime compatibility checks and the existing tests at each step; use `references/toolchain.md` when it identifies a suitable tool.
    6. Plan deployment rollback and keep database changes separate.

    This is signposting only. The skill does not verify migration steps, tool behavior, or compatibility with the pre-8.1 version. A migration target does not change the declared version. Continue to stop code generation until the user declares that the project's current version is supported.

    Once a supported version is declared or accepted, keep it fixed for the session. Do not ask again to re-confirm the version. If a project declares PHP 8.1 or 8.2, warn the user. State that the declared version is end of life. Use only code compatible with the fixed PHP version in the main answer.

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

    A framework file extends the universal reference files. When a conflict occurs, the framework file takes precedence only for naming, layout, and framework API conventions. A framework file never overrides the security rules in `references/security.md` or the universal rules in the other reference files.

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

    > PHP 8.2 is behind Laravel 13, which requires PHP 8.3 or newer. Preferred: raise PHP to PHP 8.3 or newer. Alternative: use Laravel 12 with PHP 8.2 and accept the PHP end-of-life warning and Laravel security-only warning. Which option do you want?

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

Read each matching file once. Never pre-load files. Apply every matching condition.

When writing, changing, reviewing, debugging, or improving PHP code, read `references/style.md`, `references/naming.md`, `references/types.md`, and `references/versions.md`. Do not load these files for a PHP question that involves no code work.

When the session-start protocol selects Laravel, Symfony, or CodeIgniter 4, read and keep active only its framework file: `references/frameworks/laravel.md` for Laravel, `references/frameworks/symfony.md` for Symfony, or `references/frameworks/codeigniter.md` for CodeIgniter 4. Do not detect the framework again here. Do not load other framework files. Read the active framework file together with the baseline and topic files, never instead of them.

For any coding task, read every topic file below whose condition matches the actual subject of the task or the code under review. Ignore incidental mentions. Multiple topic files may apply. For a review task, match conditions against the reviewed code itself.

- **Reviewing, improving, or debugging existing code**: read `references/review.md` and `references/pitfalls.md`.
- **Handling errors, exceptions, error suppression, or custom error types**: read `references/error-handling.md`.
- **Working with security, code execution, input validation, SQL, XSS, CSRF, authentication, authorization, cryptography, temporary files, or file permissions**: read `references/security.md`.
- **Creating or changing project or package layout, PSR-4 mapping, or `composer.json` structure**: read `references/project-structure.md`.
- **Selecting, evaluating, or managing packages and dependencies**: read `references/packages.md`.
- **Working with configuration management, environment variables, validation, or config-object redaction**: read `references/configuration.md`.
- **Handling runtime capabilities, OS-specific APIs, platform differences, architecture, fallbacks, or supported-platform tests**: read `references/portability.md`.
- **Building or changing CLI argument parsing, exit codes, standard streams, signal-driven shutdown, or testable command entrypoints**: read `references/cli-applications.md`.
- **Working with database access, PDO, transactions, NULL handling, or migrations**: read `references/database.md`.
- **Making outbound HTTP requests or configuring timeouts, TLS verification, redirects, SSRF protection, retries, PSR-18, or PSR-7**: read `references/http-clients.md`.
- **Encoding or decoding JSON, UTF-8, numbers, dates, NDJSON, or JSON boundaries**: read `references/encoding.md`.
- **Working with performance, OPcache, caching, profiling, or query optimization**: read `references/performance.md`.
- **Working with structured logging, PSR-3, Monolog, log context, correlation IDs, metrics, tracing, or OpenTelemetry**: read `references/observability.md`.
- **Writing or reviewing tests, PHPUnit, mocking, data providers, or coverage**: read `references/testing.md`.
- **Configuring linting, static analysis, PHPStan, PHP CS Fixer, Rector, or tooling**: read `references/toolchain.md`.
- **Changing CI/CD, CI pipelines, GitHub Actions, pre-commit hooks, or dependency update automation**: read `references/ci.md`.
- **Working with PHPDoc tags, DocBlocks, generics, array shapes, or `@template`**: read `references/phpdoc.md`.
- **Using cross-version language features without a dedicated topic owner (`#[\Override]`, dynamic class constant fetch, PHP 8.4 array helpers, pipe operator, constant expressions, attributes on compile-time non-class constants, or partial function application)**: read `references/version-features.md`.

For a PHP question that involves no code work, read only the topic files whose conditions match the question. If no condition matches, read no file.
