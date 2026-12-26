# Audit guide

Date: 2026-12-25

This file is the recurring reference for audits of `php-standards`. It contains the audit baseline, process, verification gates, publish sequence, consolidated verification sources, and maintenance triggers. Per-audit findings, plans, and verification results live in a separate dated audit file.

## Audit file structure and naming

- `audit/audit-guide.md`: this recurring guide. It spans all audits and records the audit history.
- `audit/audit-YYYY-MM.md`: one file per audit, named by year and month. The current audit is `audit/audit-2026-12.md`.
- Use `audit/audit-YYYY-MM-DD.md` when two audits happen in the same month.
- Record the target release, phase, and scope in the audit file header, not in the filename.
- `ISSUES.md` is the untracked working list for pending issues. It is not added to `.gitignore` because it will be deleted once the pending issues are resolved. Do not stage or commit it.
- When a pending item in `ISSUES.md` is resolved, append its record to the current audit file. When a new audit starts, create a new dated audit file and add it to the audit history table below.

## Audit history

| Date    | Target                | Phase       | File                     | Status                                                       |
| ------- | --------------------- | ----------- | ------------------------ | ------------------------------------------------------------ |
| 2026-12 | `php-standards` 1.0.0 | Pre-release | `audit/audit-2026-12.md` | 42 resolved issues recorded; 3 pending issues in `ISSUES.md` |

## Audit baseline and locked decisions

- Minimum default baseline: **PHP 8.3**. PHP 8.3 remains in security support through 31 December 2027. PHP 8.1 is EOL and PHP 8.2 reaches EOL on 31 December 2026.
- New-project target: recommend **PHP 8.5** for greenfield projects, with PHP 8.6 acceptable when dependencies support it. PHP 8.3 is the compatibility floor, not the recommended target for new projects.
- Project override: if a project declares PHP 8.1 or 8.2, obey the project constraint and warn that the version is EOL or near EOL. Do not silently generate newer syntax.
- Coverage: PHP 8.3 through PHP 8.6.
- Coverage statement in `README.md`: `Reviewed against PHP 8.3 to 8.6 (2026-12).`
- Coverage metadata in `php-standards/SKILL.md`: `php_reviewed: 8.6.1` under `metadata`, unquoted. Use the latest PHP 8.6 patch at review time.
- Coverage line in `php-standards/SKILL.md` Scope: `Coverage baseline: PHP 8.3 through PHP 8.6, reviewed against PHP 8.6.1 (released 2026-12-17).`
- Framework scope: Laravel, Symfony, and CodeIgniter 4 are included in 1.0.0 and receive a full content audit.
- Em dashes: forbidden in every repository file. Use a hyphen, colon, comma, semicolon, or parentheses.
- Sources and audit notes: keep them in `audit/`, visible in the repository for proof and later rework. Do not add citations or reviewer-facing material inside `php-standards/`.
- Current framework policy baselines: Laravel 13 baseline and new-project target, Laravel 12 override only; Symfony 7.4 LTS baseline, Symfony 8.2 new-project target, Symfony 8.1 and 6.4 LTS override only; CodeIgniter 4.7.x baseline and new-project target, 4.6.x and older 4.x override only, 3.x unsupported legacy. Exact support tables are owned by the three framework files.
- Update the date-sensitive coverage and baseline values when a new audit changes them.

## Priority definitions

- **P0**: factual, security, version, or internal-consistency defects. Required before the initial commit.
- **P1**: repository, documentation, and verification work. Required before the initial commit.
- **P2**: follow-up work after the first release.

## Audit process and record conventions

1. Verify the finding against the current files and authoritative sources. Record whether it is real, stale, or no defect.
2. Verify the proposed solution. Identify scope constraints and interactions with other items.
3. Write a detailed implementation plan with file-level steps and verification criteria.
4. Apply one change at a time within the authorized scope.
5. Run the applicable verification gates and record the issue-specific results, including commands, PHP versions, tool versions, fixtures, and observed output.
6. Record the issue in the current audit file with priority, files, outcome, finding verification, solution assessment, plan, changes applied, issue-specific verification, and remaining follow-up.
7. Do not include routine repeated checks, such as per-issue em-dash, structural, or Markdown checks, unless the check is the subject of the issue or its result is issue-specific.
8. One file owns each rule. Restatements must name the owning file and must not add or weaken a requirement.
9. Keep `php-standards/` free of citations and reviewer-facing material. Keep all sources in this guide and issue-specific source mapping in the audit file.

## Verification gates

### Local repository checks

- `bash scripts/structural-check.sh`: frontmatter, metadata scalar quoting, MIT license, no symlinks in the skill directory, routing table against disk, cross-reference resolution, and no em dashes in repository files. The structural check excludes `audit/` and `tmp/` from its em-dash scan; scan `audit/` separately.
- Markdown check: `python3 "$HOME/.config/opencode/skills/markdown-format/scripts/fix_markdown.py" --check <files>`.
- Em-dash and en-dash scan over changed files, including `audit/`.
- `shellcheck scripts/*.sh`.
- `bash scripts/check-action-pins.sh`: every third-party `uses:` line must use a full semantic version tag.
- `bash scripts/check-version.sh` and `bash scripts/check-version.sh --tag v1.0.0`: `metadata.version`, the top changelog section, and the tag must agree.
- Release artifact smoke tests: run `bash scripts/package.sh --output-dir <temp>` and `bash scripts/single-page.sh --output-dir <temp>`; verify the ZIP contains only the skill folder and mirrors its tree, and the single-page text contains only `SKILL.md` and the reference Markdown files with balanced BEGIN and END boundaries and one boundary token.

### Content and version verification

- Lint changed PHP snippets with `php -l` on PHP 8.1 through 8.6.
- Run runtime probes on PHP 8.1 through 8.6 for version-dependent behavior and deprecation claims.
- Use an ignored Composer fixture with current PHPStan, Larastan, PHP CS Fixer, PHPUnit, and Rector versions to execute configuration blocks and examples. Re-verify the `toolchain.md` blocks: run GrumPHP in a temporary Git repository with PHPUnit configured and run Larastan in a minimal Laravel application with `bootstrap/app.php`. Run the PHPUnit attribute and data provider examples, re-verify the `phpdoc.md` examples, and run Rector in dry-run mode.
- Verify `LIBXML_NO_XXE` on PHP 8.4 or later with libxml 2.13.0 or later. The official PHP 8.4 image uses libxml 2.9.14, so use a custom container or build. Confirm `defined('LIBXML_NO_XXE')` is true, `LIBXML_NONET | LIBXML_NOENT | LIBXML_NO_XXE` blocks external entities without leaking local files, and the `libxml_set_external_entity_loader()` fallback returning `null` also blocks external entities. Record the environment, libxml version, and result in the audit file.
- Verify PHPStan and Psalm claims on executable examples at the stated levels; mark non-executable examples as illustrative.
- Verify framework APIs, support dates, PHP compatibility, and tool package names against official framework and tool sources.
- Treat PHP 8.0 and earlier as unsupported and out of scope.

### Skill validators and link checks

- `agentskills validate php-standards`.
- SkillMD lint in strict mode.
- Link checker over Markdown files. Keep only the temporary release-page exclusion `github.com/balinomad-skills/php-standards/releases` until the first release exists. Do not exclude GitHub repository links, the SkillMD badge or listing, or the skills.sh listing because they resolve after repository creation or indexing.

### CI jobs and gate

The CI workflow has these jobs:

- `shellcheck`
- `structural-check`
- `skillmd-lint`
- `link-check`
- `release-tools`: Agent Skills validator, actionlint, and release artifact smoke tests
- `action-pins`
- `ci-gate`: requires all jobs to succeed

### Pass criteria and recording

- Every gate applicable to the change passes, or the failure is documented with its cause and resolution.
- Record issue-specific verification results in the audit file. Record reusable gate definitions here.
- Maintain a claim ledger in the current audit file for version-gated, security, and tool-specific claims, with source, date, and verdict. Every P0 finding must have a source and a resolution.
- Git-dependent checks run only after the repository exists; record their results in the current audit file when they run.

## Publish sequence

This is the reusable sequence for the first release and later releases. Pending execution items stay in `ISSUES.md` until completed.

1. Align `CHANGELOG.md` with the actual initial commit date in `YYYY-MM-DD` form after the initial commit exists. Keep `## [1.0.0] - ` and `Initial release.` only under the top section. Do not guess the date before the initial commit.
2. Verify version alignment with `bash scripts/check-version.sh` and `bash scripts/check-version.sh --tag v1.0.0`.
3. Confirm `ISSUES.md` remains untracked and is not staged or committed. It is not ignored.
4. Verify `.gitignore` keeps `audit/` visible and ignores only editor and OS artifacts plus existing `.directory` and `tmp/`.
5. After the repository is initialized, run `actionlint -no-color` and verify no workflow errors.
6. Run the GrumPHP check in a temporary Git repository with PHPUnit configured.
7. Create the GitHub repository `balinomad-skills/php-standards`, initialize Git on `master` to match the CI trigger, commit after the pre-commit phases pass, and push `master`. Verify CI starts on the first push.
8. Wait for the CI gate to pass. Verify the first CI link check passes without new listing exclusions, keeping only the release-page exclusion until the first release.
9. After repository creation, verify the Discussions link in `.github/ISSUE_TEMPLATE/config.yml` resolves; enable Discussions if needed.
10. Protect `master` and version tags, enable private vulnerability reporting so `SECURITY.md` points to a working path, and confirm Dependabot is active.
11. Tag the release commit `v1.0.0` after `bash scripts/check-version.sh --tag v1.0.0` passes on that commit, and push the tag.
12. Verify the release workflow publishes `php-standards.zip` and `php-standards.txt`.
13. Download both release assets, unzip the ZIP into a temporary skills directory, verify the installed folder contains `SKILL.md` and all references, verify the single-page text reconstructs the expected file list, confirm no repository files are installed as part of the skill, and verify the assets match the repository content.
14. After the first release, remove the temporary release-page link exclusion from `.github/workflows/ci.yml` and verify CI passes without it.
15. Record the release verification and any follow-up results in the current audit file.

## Verification sources

This list consolidates the sources from `ISSUES.md` and the 21 per-issue audit files that were merged into `audit/audit-2026-12.md`. Issue records reference these sources by URL and state which source verified which claim.

### PHP language, support, and manual

- APCu configuration: https://www.php.net/manual/en/apcu.configuration.php
- APCu introduction: https://www.php.net/manual/en/book.apcu.php
- PHP manual JsonSerializable: https://www.php.net/manual/en/class.jsonserializable.php
- PHP exception hierarchy: https://www.php.net/manual/en/class.outofrangeexception.php
- PHP manual Serializable: https://www.php.net/manual/en/class.serializable.php
- PHP manual DateTimeImmutable::createFromFormat: https://www.php.net/manual/en/datetimeimmutable.createfromformat.php
- PHP manual DateTimeImmutable::getLastErrors: https://www.php.net/manual/en/datetimeimmutable.getlasterrors.php
- PHP manual array_keys: https://www.php.net/manual/en/function.array-keys.php
- assert_options(): https://www.php.net/manual/en/function.assert-options.php
- curl_close(): https://www.php.net/manual/en/function.curl-close.php
- curl_share_close(): https://www.php.net/manual/en/function.curl-share-close.php
- define(): https://www.php.net/manual/en/function.define.php
- PHP manual empty: https://www.php.net/manual/en/function.empty.php
- finfo_close(): https://www.php.net/manual/en/function.finfo-close.php
- get_class(): https://www.php.net/manual/en/function.get-class.php
- get_parent_class(): https://www.php.net/manual/en/function.get-parent-class.php
- imagedestroy(): https://www.php.net/manual/en/function.imagedestroy.php
- PHP manual in_array: https://www.php.net/manual/en/function.in-array.php
- PHP manual json_decode: https://www.php.net/manual/en/function.json-decode.php
- libxml entity loader deprecation: https://www.php.net/manual/en/function.libxml-disable-entity-loader.php
- preg_replace(): https://www.php.net/manual/en/function.preg-replace.php
- spl_object_hash(): https://www.php.net/manual/en/function.spl-object-hash.php
- strftime(): https://www.php.net/manual/en/function.strftime.php
- PHP manual strtotime: https://www.php.net/manual/en/function.strtotime.php
- utf8_decode(): https://www.php.net/manual/en/function.utf8-decode.php
- utf8_encode(): https://www.php.net/manual/en/function.utf8-encode.php
- xml_parser_free(): https://www.php.net/manual/en/function.xml-parser-free.php
- PHP 8.1 enums: https://www.php.net/manual/en/language.enumerations.php
- PHP manual late static bindings: https://www.php.net/manual/en/language.oop5.late-static-bindings.php
- PHP manual magic methods: https://www.php.net/manual/en/language.oop5.magic.php
- PHP manual comparison operators: https://www.php.net/manual/en/language.operators.comparison.php
- PHP manual error control operators: https://www.php.net/manual/en/language.operators.errorcontrol.php
- PHP manual array types: https://www.php.net/manual/en/language.types.array.php
- PHP strict typing: https://www.php.net/manual/en/language.types.declarations.php#language.types.declarations.strict
- PHP manual integer types: https://www.php.net/manual/en/language.types.integer.php
- PHP manual variables basics: https://www.php.net/manual/en/language.variables.basics.php
- libxml constants: https://www.php.net/manual/en/libxml.constants.php
- PHP 8.0 incompatible changes: https://www.php.net/manual/en/migration80.incompatible.php
- PHP 8.1 deprecated features: https://www.php.net/manual/en/migration81.deprecated.php
- PHP 8.1 to 8.6 incompatible changes: https://www.php.net/manual/en/migration81.incompatible.php
- PHP 8.2 deprecated features: https://www.php.net/manual/en/migration82.deprecated.php
- PHP 8.3 deprecated features: https://www.php.net/manual/en/migration83.deprecated.php
- PHP 8.4 new global constants: https://www.php.net/manual/en/migration84.constants.php
- PHP 8.4 deprecated features: https://www.php.net/manual/en/migration84.deprecated.php
- PHP 8.4 #[\Deprecated] attribute: https://www.php.net/manual/en/migration84.new-features.php
- PHP 8.5 deprecated features: https://www.php.net/manual/en/migration85.deprecated.php
- PHP 8.5 new features, pipe operator and clone() with $withProperties: https://www.php.net/manual/en/migration85.new-features.php
- PHP 8.6 deprecated features: https://www.php.net/manual/en/migration86.deprecated.php
- OPcache configuration: https://www.php.net/manual/en/opcache.configuration.php
- PASSWORD_ARGON2ID and password installation: https://www.php.net/manual/en/password.constants.php
- Password Argon2 installation: https://www.php.net/manual/en/password.installation.php
- ReflectionProperty::setAccessible(): https://www.php.net/manual/en/reflectionproperty.setaccessible.php
- PHP supported versions: https://www.php.net/supported-versions.php

### PSR, PER, and PHPDoc standards

- PHP-FIG repository tags: https://api.github.com/repos/php-fig/per-coding-style/tags
- PSR-19 PHPDoc tags: https://github.com/php-fig/fig-standards/blob/master/proposed/phpdoc-tags.md
- PSR-5 PHPDoc: https://github.com/php-fig/fig-standards/blob/master/proposed/phpdoc.md
- PER Coding Style 3.0.0 specification: https://github.com/php-fig/per-coding-style/blob/3.0.0/spec.md
- PER Coding Style 3.1.0 specification: https://github.com/php-fig/per-coding-style/blob/3.1.0/spec.md
- PER 3.0 to 3.1 migration document: https://github.com/php-fig/per-coding-style/blob/master/migration-3.1.md
- PHP-FIG coding style: https://www.php-fig.org/per/coding-style/
- PSR-1 Basic Coding Standard: https://www.php-fig.org/psr/psr-1/
- PSR-11 Container Interface: https://www.php-fig.org/psr/psr-11/
- PSR-12 Extended Coding Style: https://www.php-fig.org/psr/psr-12/
- PSR-16 cache interface: https://www.php-fig.org/psr/psr-16/
- PSR-3 Logger Interface: https://www.php-fig.org/psr/psr-3/
- PSR-4 Autoloader: https://www.php-fig.org/psr/psr-4/
- PSR-6: https://www.php-fig.org/psr/psr-6/

### PHP tooling, testing, and static analysis

- PHP CS Fixer PHP 8.3 migration set: https://cs.symfony.com/doc/ruleSets/PHP8x3Migration.html
- PHP CS Fixer rule sets: https://cs.symfony.com/doc/ruleSets/index.html
- PHPUnit 12.5 CLI options: https://docs.phpunit.de/en/12.5/
- PHPUnit 12.5 attributes: https://docs.phpunit.de/en/12.5/attributes.html
- PHPUnit 12.5 organizing tests: https://docs.phpunit.de/en/12.5/organizing-tests.html
- PHPCompatibility repository: https://github.com/PHPCompatibility/PHPCompatibility
- phpDocumentor 3.0 release: https://github.com/phpDocumentor/phpDocumentor/releases/tag/v3.0.0
- GrumPHP PHP-CS-Fixer task: https://github.com/phpro/grumphp/blob/v2.x/doc/tasks/phpcsfixer.md
- GrumPHP PHPStan task: https://github.com/phpro/grumphp/blob/v2.x/doc/tasks/phpstan.md
- PHPStan deprecation rules: https://github.com/phpstan/phpstan-deprecation-rules
- PHPStan 2.x upgrade guide: https://github.com/phpstan/phpstan/blob/2.4.x/UPGRADING.md
- Rector repository: https://github.com/rectorphp/rector
- PHP CS Fixer package: https://packagist.org/packages/friendsofphp/php-cs-fixer
- Larastan package: https://packagist.org/packages/larastan/larastan
- Abandoned Larastan package: https://packagist.org/packages/nunomaduro/larastan
- PHPCompatibility package: https://packagist.org/packages/phpcompatibility/php-compatibility
- PHPStan package: https://packagist.org/packages/phpstan/phpstan
- PHPStan deprecation rules package: https://packagist.org/packages/phpstan/phpstan-deprecation-rules
- PHPUnit package: https://packagist.org/packages/phpunit/phpunit
- Rector package: https://packagist.org/packages/rector/rector
- Pest writing tests: https://pestphp.com/docs/writing-tests
- PHPStan generics: https://phpstan.org/blog/generics-in-php-using-phpdocs
- PHPStan configuration reference: https://phpstan.org/config-reference
- PHPStan rule levels: https://phpstan.org/user-guide/rule-levels
- PHPStan PHPDoc types: https://phpstan.org/writing-php-code/phpdoc-types
- PHPStan PHPDoc basics: https://phpstan.org/writing-php-code/phpdocs-basics
- PHPUnit 12 metadata removal: https://phpunit.de/announcements/phpunit-12.html
- PHPUnit 13 announcement: https://phpunit.de/announcements/phpunit-13.html
- Psalm supported annotations: https://psalm.dev/docs/annotating_code/supported_annotations/
- Psalm templating: https://psalm.dev/docs/annotating_code/templated_annotations/
- Psalm callable types: https://psalm.dev/docs/annotating_code/type_syntax/callable_types/
- Psalm scalar types: https://psalm.dev/docs/annotating_code/type_syntax/scalar_types/
- Psalm configuration: https://psalm.dev/docs/running_psalm/configuration/
- https://raw.githubusercontent.com/CodeIgniter/phpstan-codeigniter/0484de218bf74ee93d90c0366de713e69ab06ae9/README.md
- https://raw.githubusercontent.com/CodeIgniter/phpstan-codeigniter/0484de218bf74ee93d90c0366de713e69ab06ae9/extension.neon
- https://raw.githubusercontent.com/CodeIgniter/phpstan-codeigniter/e959fb0841c29a01870aa6570f3095f42e1057ad/README.md
- https://raw.githubusercontent.com/CodeIgniter/phpstan-codeigniter/e959fb0841c29a01870aa6570f3095f42e1057ad/extension.neon
- Pest source: https://raw.githubusercontent.com/pestphp/pest/3.x/src/Functions.php
- https://raw.githubusercontent.com/pestphp/pest/4.x/src/Functions.php
- https://raw.githubusercontent.com/pestphp/pest/5.x/src/Functions.php
- https://raw.githubusercontent.com/phpstan/phpstan-symfony/2.1.x/README.md
- https://raw.githubusercontent.com/phpstan/phpstan-symfony/2.1.x/extension.neon
- https://raw.githubusercontent.com/phpstan/phpstan-symfony/2.1.x/src/Symfony/XmlServiceMapFactory.php
- PHPStan CodeIgniter extension: https://repo.packagist.org/p2/codeigniter/phpstan-codeigniter.json
- Pest package metadata: https://repo.packagist.org/p2/pestphp/pest.json
- PHPStan Symfony extension: https://repo.packagist.org/p2/phpstan/phpstan-symfony.json

### Laravel

- Laravel 12 CSRF documentation: https://github.com/laravel/docs/blob/12.x/csrf.md
- Laravel 12 Eloquent documentation: https://github.com/laravel/docs/blob/12.x/eloquent.md
- Laravel 12 events documentation: https://github.com/laravel/docs/blob/12.x/events.md
- Laravel 12 release notes and support policy: https://github.com/laravel/docs/blob/12.x/releases.md
- Laravel 12 testing documentation: https://github.com/laravel/docs/blob/12.x/testing.md
- Laravel 13 CSRF documentation: https://github.com/laravel/docs/blob/13.x/csrf.md
- Laravel 13 Eloquent documentation: https://github.com/laravel/docs/blob/13.x/eloquent.md
- Laravel 13 events documentation: https://github.com/laravel/docs/blob/13.x/events.md
- Laravel 13 file storage documentation: https://github.com/laravel/docs/blob/13.x/filesystem.md
- Laravel 13 Horizon documentation: https://github.com/laravel/docs/blob/13.x/horizon.md
- Laravel 13 Pint documentation: https://github.com/laravel/docs/blob/13.x/pint.md
- Laravel 13 release notes and support policy: https://github.com/laravel/docs/blob/13.x/releases.md
- Laravel 13 testing documentation: https://github.com/laravel/docs/blob/13.x/testing.md
- Laravel 13 upgrade guide: https://github.com/laravel/docs/blob/13.x/upgrade.md
- Laravel 13 validation documentation: https://github.com/laravel/docs/blob/13.x/validation.md
- Laravel 12 test stub: https://github.com/laravel/framework/blob/12.x/src/Illuminate/Foundation/Console/stubs/test.stub
- Laravel 12 contracts: https://github.com/laravel/framework/tree/12.x/src/Illuminate/Contracts
- https://raw.githubusercontent.com/laravel/docs/12.x/eloquent-resources.md
- https://raw.githubusercontent.com/laravel/docs/12.x/eloquent.md
- https://raw.githubusercontent.com/laravel/docs/12.x/events.md
- Laravel Pint documentation: https://raw.githubusercontent.com/laravel/docs/12.x/pint.md
- Laravel testing and version records: https://raw.githubusercontent.com/laravel/docs/12.x/testing.md
- Resource collection naming: https://raw.githubusercontent.com/laravel/docs/13.x/eloquent-resources.md
- Eloquent mass assignment and scopes: https://raw.githubusercontent.com/laravel/docs/13.x/eloquent.md
- Event discovery and manual registration: https://raw.githubusercontent.com/laravel/docs/13.x/events.md
- Horizon: https://raw.githubusercontent.com/laravel/docs/13.x/horizon.md
- Migration timestamps: https://raw.githubusercontent.com/laravel/docs/13.x/migrations.md
- https://raw.githubusercontent.com/laravel/docs/13.x/pint.md
- Official Laravel 13 support policy: https://raw.githubusercontent.com/laravel/docs/13.x/releases.md
- https://raw.githubusercontent.com/laravel/docs/13.x/testing.md
- https://raw.githubusercontent.com/laravel/framework/12.x/src/Illuminate/Database/Eloquent/Attributes/Fillable.php
- https://raw.githubusercontent.com/laravel/framework/12.x/src/Illuminate/Database/Eloquent/Attributes/Unguarded.php
- https://raw.githubusercontent.com/laravel/framework/12.x/src/Illuminate/Database/Migrations/MigrationCreator.php
- CSRF and request-forgery middleware: https://raw.githubusercontent.com/laravel/framework/12.x/src/Illuminate/Foundation/Configuration/Middleware.php
- https://raw.githubusercontent.com/laravel/framework/12.x/src/Illuminate/Foundation/Http/Middleware/ValidateCsrfToken.php
- https://raw.githubusercontent.com/laravel/framework/13.x/src/Illuminate/Database/Eloquent/Attributes/Fillable.php
- https://raw.githubusercontent.com/laravel/framework/13.x/src/Illuminate/Database/Eloquent/Attributes/Scope.php
- https://raw.githubusercontent.com/laravel/framework/13.x/src/Illuminate/Database/Eloquent/Attributes/Unguarded.php
- https://raw.githubusercontent.com/laravel/framework/13.x/src/Illuminate/Database/Migrations/MigrationCreator.php
- https://raw.githubusercontent.com/laravel/framework/13.x/src/Illuminate/Foundation/Configuration/Middleware.php
- https://raw.githubusercontent.com/laravel/framework/13.x/src/Illuminate/Foundation/Http/Middleware/PreventRequestForgery.php
- https://raw.githubusercontent.com/laravel/framework/13.x/src/Illuminate/Foundation/Http/Middleware/ValidateCsrfToken.php
- https://raw.githubusercontent.com/laravel/framework/13.x/src/Illuminate/Foundation/Http/Middleware/VerifyCsrfToken.php
- Composer constraints: https://raw.githubusercontent.com/laravel/framework/v13.0.0/composer.json requires ph...: https://raw.githubusercontent.com/laravel/framework/v12.0.0/composer.json
- https://raw.githubusercontent.com/laravel/framework/v12.3.0/src/Illuminate/Database/Eloquent/Attributes/Scope.php
- https://raw.githubusercontent.com/laravel/framework/v12.4.0/src/Illuminate/Database/Eloquent/Attributes/Scope.php
- Composer constraints: https://raw.githubusercontent.com/laravel/framework/v13.0.0/composer.json
- https://raw.githubusercontent.com/laravel/pint/main/resources/presets/laravel.php
- https://raw.githubusercontent.com/laravel/pint/main/resources/presets/per.php
- Laravel Pint presets: https://raw.githubusercontent.com/laravel/pint/main/resources/presets/psr12.php
- Larastan: https://repo.packagist.org/p2/larastan/larastan.json
- Latest releases on Packagist: https://repo.packagist.org/p2/laravel/framework.json
- Laravel Pint package metadata: https://repo.packagist.org/p2/laravel/pint.json
- https://repo.packagist.org/p2/nunomaduro/larastan.json

### Symfony and Doctrine

- https://raw.githubusercontent.com/doctrine/orm/3.7.x/UPGRADE.md
- Doctrine mapping and naming: https://raw.githubusercontent.com/symfony/recipes/main/doctrine/doctrine-bundle/2.13/config/packages/doctrine.yaml
- https://raw.githubusercontent.com/symfony/symfony-docs/6.4/doctrine.rst
- https://raw.githubusercontent.com/symfony/symfony-docs/7.4/doctrine.rst
- https://raw.githubusercontent.com/symfony/symfony-docs/8.2/validation.rst
- https://raw.githubusercontent.com/symfony/symfony/6.4/CHANGELOG-6.4.md
- https://raw.githubusercontent.com/symfony/symfony/6.4/composer.json
- https://raw.githubusercontent.com/symfony/symfony/6.4/src/Symfony/Bundle/SecurityBundle/DependencyInjection/SecurityExtension.php
- https://raw.githubusercontent.com/symfony/symfony/6.4/src/Symfony/Component/Security/Core/Authorization/Voter/Vote.php
- https://raw.githubusercontent.com/symfony/symfony/6.4/src/Symfony/Component/Security/Core/Authorization/Voter/Voter.php
- https://raw.githubusercontent.com/symfony/symfony/6.4/src/Symfony/Component/Validator/Exception/ValidationFailedException.php
- https://raw.githubusercontent.com/symfony/symfony/7.4/CHANGELOG-7.4.md
- https://raw.githubusercontent.com/symfony/symfony/7.4/composer.json
- https://raw.githubusercontent.com/symfony/symfony/7.4/src/Symfony/Component/Security/Core/Authorization/Voter/Voter.php
- https://raw.githubusercontent.com/symfony/symfony/7.4/src/Symfony/Component/Validator/Exception/ValidationFailedException.php
- https://raw.githubusercontent.com/symfony/symfony/8.1/CHANGELOG-8.1.md
- https://raw.githubusercontent.com/symfony/symfony/8.1/composer.json
- https://raw.githubusercontent.com/symfony/symfony/8.1/src/Symfony/Component/Security/Core/Authorization/Voter/Voter.php
- https://raw.githubusercontent.com/symfony/symfony/8.1/src/Symfony/Component/Validator/Exception/ValidationFailedException.php
- https://raw.githubusercontent.com/symfony/symfony/8.2/CHANGELOG-8.2.md
- Branch Composer constraints: https://raw.githubusercontent.com/symfony/symfony/8.2/composer.json
- https://raw.githubusercontent.com/symfony/symfony/8.2/src/Symfony/Bundle/FrameworkBundle/Controller/AbstractController.php
- https://raw.githubusercontent.com/symfony/symfony/8.2/src/Symfony/Bundle/SecurityBundle/DependencyInjection/SecurityExtension.php
- https://raw.githubusercontent.com/symfony/symfony/8.2/src/Symfony/Component/Security/Core/Authorization/Voter/Vote.php
- Voter attribute, autoconfiguration, and signatures: https://raw.githubusercontent.com/symfony/symfony/8.2/src/Symfony/Component/Security/Core/Authorization/Voter/Voter.php
- Validation behavior: https://raw.githubusercontent.com/symfony/symfony/8.2/src/Symfony/Component/Validator/Exception/ValidationFailedException.php
- https://raw.githubusercontent.com/symfony/symfony/v6.4.53/composer.json
- https://raw.githubusercontent.com/symfony/symfony/v7.4.27/composer.json
- https://raw.githubusercontent.com/symfony/symfony/v8.1.15/composer.json
- https://raw.githubusercontent.com/symfony/symfony/v8.2.2/composer.json
- Testing bundles: https://repo.packagist.org/p2/dama/doctrine-test-bundle.json
- https://repo.packagist.org/p2/doctrine/doctrine-fixtures-bundle.json
- Symfony coding standards: https://symfony.com/doc/current/contributing/code/standards.html
- Symfony releases and support policy: https://symfony.com/releases
- Official releases: https://symfony.com/releases and: https://symfony.com/releases.json

### CodeIgniter

- Latest release: CodeIgniter 4.7.7, released 2026-12-06. Sources: https://codeigniter.com/user_guide/changel...: https://api.github.com/repos/codeigniter4/CodeIgniter4/releases/tags/v4.7.7
- Latest release: CodeIgniter 4.7.7, released 2026-12-06. Sources: https://codeigniter.com/user_guide/changelogs/v4.7.7.html
- https://codeigniter.com/user_guide/cli/spark_commands.html
- Documentation pages: https://codeigniter.com/user_guide/concepts/services.html
- https://codeigniter.com/user_guide/dbmgmt/migration.html
- https://codeigniter.com/user_guide/incoming/filters.html
- CodeIgniter server requirements: https://codeigniter.com/user_guide/intro/requirements.html
- https://codeigniter.com/user_guide/libraries/security.html
- https://codeigniter.com/user_guide/libraries/sessions.html
- https://codeigniter.com/user_guide/libraries/uploaded_files.html
- https://codeigniter.com/user_guide/models/model.html
- https://codeigniter.com/user_guide/testing/database.html
- https://codeigniter.com/user_guide/testing/feature.html
- CodeIgniter 4.7.7 package constraints: https://github.com/codeigniter4/CodeIgniter4/blob/v4.7.7/composer.json
- https://raw.githubusercontent.com/codeigniter4/CodeIgniter4/v4.1.6/composer.json
- CodeIgniter redirect and response types: https://raw.githubusercontent.com/codeigniter4/CodeIgniter4/v4.1.6/system/Common.php
- CodeIgniter filter interface: https://raw.githubusercontent.com/codeigniter4/CodeIgniter4/v4.1.6/system/Filters/FilterInterface.php
- CodeIgniter filter return handling: https://raw.githubusercontent.com/codeigniter4/CodeIgniter4/v4.1.6/system/Filters/Filters.php
- https://raw.githubusercontent.com/codeigniter4/CodeIgniter4/v4.1.6/system/HTTP/RedirectResponse.php
- https://raw.githubusercontent.com/codeigniter4/CodeIgniter4/v4.1.6/system/HTTP/Response.php
- https://raw.githubusercontent.com/codeigniter4/CodeIgniter4/v4.2.11/composer.json
- https://raw.githubusercontent.com/codeigniter4/CodeIgniter4/v4.2.11/system/Filters/FilterInterface.php
- https://raw.githubusercontent.com/codeigniter4/CodeIgniter4/v4.2.11/system/Filters/Filters.php
- https://raw.githubusercontent.com/codeigniter4/CodeIgniter4/v4.4.4/composer.json
- https://raw.githubusercontent.com/codeigniter4/CodeIgniter4/v4.4.4/system/Filters/FilterInterface.php
- https://raw.githubusercontent.com/codeigniter4/CodeIgniter4/v4.4.4/system/Filters/Filters.php
- https://raw.githubusercontent.com/codeigniter4/CodeIgniter4/v4.5.8/composer.json
- https://raw.githubusercontent.com/codeigniter4/CodeIgniter4/v4.5.8/system/Filters/FilterInterface.php
- https://raw.githubusercontent.com/codeigniter4/CodeIgniter4/v4.5.8/system/Filters/Filters.php
- https://raw.githubusercontent.com/codeigniter4/CodeIgniter4/v4.6.5/composer.json
- https://raw.githubusercontent.com/codeigniter4/CodeIgniter4/v4.6.5/system/Filters/FilterInterface.php
- https://raw.githubusercontent.com/codeigniter4/CodeIgniter4/v4.6.5/system/Filters/Filters.php
- PHP 8.6 verification: the official requirements page and the 4.7.7 changelog do not list PHP 8.6. Source: https://raw.githubusercontent.com/codeigniter4/CodeIgniter4/v4.7.7/CHANGELOG.md
- https://raw.githubusercontent.com/codeigniter4/CodeIgniter4/v4.7.7/app/Config/Filters.php
- https://raw.githubusercontent.com/codeigniter4/CodeIgniter4/v4.7.7/app/Config/Migrations.php
- https://raw.githubusercontent.com/codeigniter4/CodeIgniter4/v4.7.7/app/Config/Security.php
- Framework composer.json constraints: https://raw.githubusercontent.com/codeigniter4/CodeIgniter4/v4.7.7/composer.json
- https://raw.githubusercontent.com/codeigniter4/CodeIgniter4/v4.7.7/system/CLI/GeneratorTrait.php
- https://raw.githubusercontent.com/codeigniter4/CodeIgniter4/v4.7.7/system/Config/BaseService.php
- https://raw.githubusercontent.com/codeigniter4/CodeIgniter4/v4.7.7/system/Files/File.php
- Source files: https://raw.githubusercontent.com/codeigniter4/CodeIgniter4/v4.7.7/system/Filters/CSRF.php
- https://raw.githubusercontent.com/codeigniter4/CodeIgniter4/v4.7.7/system/Filters/FilterInterface.php
- https://raw.githubusercontent.com/codeigniter4/CodeIgniter4/v4.7.7/system/Filters/Filters.php
- https://raw.githubusercontent.com/codeigniter4/CodeIgniter4/v4.7.7/system/HTTP/Files/UploadedFile.php
- https://raw.githubusercontent.com/codeigniter4/CodeIgniter4/v4.7.7/system/Model.php
- https://raw.githubusercontent.com/codeigniter4/CodeIgniter4/v4.7.7/system/Security/Security.php
- https://raw.githubusercontent.com/codeigniter4/CodeIgniter4/v4.7.7/system/Session/Handlers/FileHandler.php
- https://raw.githubusercontent.com/codeigniter4/CodeIgniter4/v4.7.7/system/Test/CIUnitTestCase.php
- https://raw.githubusercontent.com/codeigniter4/shield/070237f73a1f0a584e3c7640b862a4e12b205ff3/src/Auth.php
- https://raw.githubusercontent.com/codeigniter4/shield/070237f73a1f0a584e3c7640b862a4e12b205ff3/src/Authentication/Authenticators/Session.php
- https://raw.githubusercontent.com/codeigniter4/shield/070237f73a1f0a584e3c7640b862a4e12b205ff3/src/Helpers/auth_helper.php
- https://repo.packagist.org/p2/codeigniter4/framework.json
- CodeIgniter Shield authentication helper: https://repo.packagist.org/p2/codeigniter4/shield.json

### Repository, GitHub, and workflow references

- actions/checkout releases: https://github.com/actions/checkout/releases
- https://github.com/balinomad
- https://github.com/balinomad-skills/php-standards/discussions
- https://github.com/contact/report-abuse
- shivammathur/setup-php releases: https://github.com/shivammathur/setup-php/releases
- PSR-6 CacheItemInterface source: https://raw.githubusercontent.com/php-fig/cache/master/src/CacheItemInterface.php
- PSR-6 CacheItemPoolInterface source: https://raw.githubusercontent.com/php-fig/cache/master/src/CacheItemPoolInterface.php
- PSR-16 CacheInterface source: https://raw.githubusercontent.com/php-fig/simple-cache/master/src/CacheInterface.php
- PHP 7.0 removal of /e: https://raw.githubusercontent.com/php/php-src/PHP-7.0/UPGRADING

## Maintenance triggers

Re-run the applicable audit checks and update this guide and the current audit file when any of these changes:

- A supported PHP version is added or reaches end of life.
- A PHP release changes deprecation status or removes an API.
- A supported framework line is released, reaches end of life, or changes its PHP compatibility range.
- PHPUnit, PHPStan, Larastan, PHP CS Fixer, Rector, GrumPHP, Pest, Psalm, or another referenced tool has a major release or changes configuration.
- The coverage statement, coverage metadata, or baseline in `php-standards/SKILL.md`, `README.md`, or the framework version policy tables changes.
- A new audit starts; create a dated audit file and add it to the audit history table.
- A pending one-time item in `ISSUES.md` is resolved; append its record to the current audit file and remove it from `ISSUES.md`.
