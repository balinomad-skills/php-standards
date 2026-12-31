---
description: |
  Recurring reference for audits of `php-standards`. It contains the audit baseline, process, verification gates, consolidated verification sources, and maintenance triggers. Per-audit findings, plans, and verification results live in a separate dated audit file.
updated: 2026-12-31
---

# Audit guide

## Audit file structure and naming

- `audit/audit-guide.md`: this recurring guide. It spans all audits and records the audit history.
- `audit/audit-YYYY-MM.md`: one file per audit, named by year and month.
- Use `audit/audit-YYYY-MM-DD.md` when two audits happen in the same month.
- Record the target release and scope in the audit file header, not in the filename.
- Record resolved issues in one sequential list ordered by `PHP-*` number. Do not add work-area phase groups.
- When a new audit starts, create a new dated audit file and add its date, target, and phase to the audit history table below.

## Audit history

| Date    | Target                | Phase       |
| ------- | --------------------- | ----------- |
| 2026-12 | `php-standards` 1.0.0 | Pre-release |

## Audit baseline and locked decisions

- PHP baseline, target, override policy, and coverage are owned by `php-standards/SKILL.md` and `README.md`.
- Framework policy baselines and support tables are owned by `php-standards/references/frameworks/laravel.md`, `php-standards/references/frameworks/symfony.md`, and `php-standards/references/frameworks/codeigniter.md`.
- Framework audit scope: Laravel, Symfony, and CodeIgniter 4.
- Repository content, citation, and Markdown rules are owned by `CONTRIBUTING.md`.

## Audit process and record conventions

1. Verify the finding against the current files and authoritative sources. Record whether it is real, stale, or no defect.
2. Verify the proposed solution. Identify scope constraints and interactions with other items.
3. Write a detailed implementation plan with file-level steps and verification criteria.
4. Apply one change at a time within the authorized scope.
5. Run the applicable verification gates and record the issue-specific results, including commands, PHP versions, tool versions, fixtures, and observed output.
6. Record the issue in the current audit file with files, outcome, finding verification, solution assessment, plan, changes applied, issue-specific verification, and remaining follow-up.
7. The rule ownership and restatement rules are owned by `CONTRIBUTING.md`.
8. Keep reusable sources in this guide and issue-specific source mapping in the audit file.

## Skill quality baseline audit

1. Enumerate every file under `php-standards/` and record the inventory.
2. Run the installed `skill-creator` and `skill-auditor` skills against `php-standards/` in read-only audit mode using their own workflows and criteria. Do not execute their fix steps.
3. Record one complete baseline report in temporary working storage outside the repository. Include the file inventory, skill verdicts and findings, commands and observed output, and applicable results from `## Verification gates`.
4. Merge findings from both skills that share an underlying defect or source location into one finding with all sources. Do not report sub-content separately when another finding's exact fix removes or replaces it.
5. Report every finding, blocking or non-blocking, with these fields:
   - **Source:** criterion ID or skill guidance.
   - **Location:** file path and line range.
   - **Problem:** the defect and violated rule, separate from quoted content and fix.
   - **Exact content:** quoted offending text or exact missing-content description.
   - **Impact:** effect if unfixed.
   - **Fix:** exact file paths with unique find-and-replace blocks or complete drop-in text. Use an exact fix supplied by a skill when available; otherwise create the exact change from the skill finding. Do not substitute a prose description. List alternatives with trade-offs and mark one recommended. If none exists, write `No solution identified` and state the missing information.
   - **Verification:** command or condition that proves the fix.
   - **Status:** `blocking` or `non-blocking`.
6. Record the accepted baseline report in the current audit file under `### Skill quality baseline`.

## Strict skill change verification

This workflow is optional and is not required for every skill change. Use it only when the human reviewer requests strict verification.

1. Copy the pre-change `php-standards/` skill to temporary working storage outside the repository. Record a snapshot identifier and the baseline report reference in the working notes.
2. Run the installed `skill-auditor` and `skill-creator` skills against the modified `php-standards/` skill. Record their verdicts and findings. New blocking findings or regressions block acceptance.
3. Use the `skill-creator` evaluation workflow through the local `subagent` tool. Create an after snapshot in temporary working storage outside the repository. Run the prompts defined for the change against the before and after snapshots:
   - Use separate child sessions for each snapshot and prompt.
   - Run at least three trials per prompt per snapshot.
   - Require each child to read only its assigned snapshot and return an answer plus a `ROUTING:` line listing reference files read and framework file count.
   - Grade outputs against the change assertions with a script or separate grader session.
   - Do not combine snapshots in one generation session or substitute static review for behavior comparison.
4. Apply the repository checks required by `CONTRIBUTING.md`, and compare before and after with diff, routing, link, grep, and byte and word count checks. Record the results.
5. Compare the skill audits, behavior results, deterministic checks, and baseline report. Revert any unintended behavior change, regression, routing failure, contradiction, or unproven change. If the local `subagent` tool cannot run, stop and report the blocker.
6. Record accepted verification results in the current audit file.

## Audit issue resolution process

This process applies to every audit issue, whether it originates as an accepted assessment or a new audit finding. Each resolved issue is recorded in the current dated audit file with a consecutive `PHP-*` number.

For each issue, follow this sequence:

1. **Select the next issue.** Work in the order of the current audit list unless the user changes the order.
2. **Verify the finding.** Check the current `php-standards` files, the relevant sister-repository coverage, and authoritative PHP, framework, and tool sources. Decide whether the finding is real, already covered, or not applicable to PHP. When the finding or solution introduces an external action, package, tool, binary, service, or source, apply the third-party trust and supply-chain review in `## Verification gates`. Record the evidence and sources.
3. **Assess the solution.** Identify the correct universal owning file and any framework-specific owner for the topic, scope, constraints, interactions with existing rules, duplication risks, and version gates. For recommended external dependencies, record the trust evidence and pinning decision. Decide whether a change is required or whether the issue should be closed as `No change required` or `Stale`.
4. **Write a detailed implementation plan.** Include file-level steps, exact proposed changes or drop-in text, verification criteria, and any open questions that need user decisions.
5. **Discuss issue-specific problems.** Present finding verification, solution assessment, the implementation plan, and open questions to the user. Resolve scope, wording, ownership, and design decisions before implementation.
6. **Confirm readiness.** Ask whether the issue is ready to implement. Do not implement until the user accepts the solution and explicitly requests implementation.
7. **Implement.** Apply one change at a time within the accepted scope. Do not change unrelated files, rules, examples, or framework coverage.
8. **Verify.** Run the applicable verification gates and issue-specific checks: PHP lint and runtime probes on every supported and override-eligible PHP version defined in `php-standards/SKILL.md`, Composer or tool fixtures where relevant, framework and version source checks, the framework ownership review when framework or universal rules change, the repository checks required by `CONTRIBUTING.md`, and the skill-use check. The skill-use check exercises representative prompts to confirm that the routing rules load the owning file, the new guidance is applied, and no contradictory rule is triggered. Record issue-specific commands, versions, fixtures, prompts, and observed output.
9. **Resolve and record.** After verification passes and the user accepts the result:
   - Assign the next consecutive `PHP-*` number after the highest resolved issue in the current audit file when the issue does not already have one. Issues already tracked as `PHP-*` keep their existing number.
   - Add or update the issue in the audit issue index with its files and outcome.
   - Add or update the resolved issue section in the current audit file as the next sequential `PHP-*` entry. Do not add phase or work-area group headings.
   - Include files, outcome, finding verification, solution assessment, detailed implementation plan, changes applied, issue-specific verification, and remaining follow-up.
   - Record sources, environment, tool versions, commands, fixtures, prompts, and observed output in the issue audit notes. Add reusable sources to this guide only when they are not already present.

## Verification gates

### Local repository checks

- Run the repository checks required by `CONTRIBUTING.md` for changed files. The structural check excludes `audit/` and `tmp/`; check changed audit files against the Markdown conventions owned by `CONTRIBUTING.md` separately.
- Markdown check: run the `markdown-format` skill's `fix_markdown.py --check` on the changed files.
- `shellcheck scripts/*.sh`.
- `bash scripts/check-action-pins.sh`: the required pin format is owned by `CONTRIBUTING.md`.
- `bash scripts/check-version.sh` and `bash scripts/check-version.sh --tag vX.Y.Z`: the version, changelog, and tag agreement rules are owned by `CONTRIBUTING.md`.
- Release artifact smoke tests: run `bash scripts/package.sh --output-dir <temp>` and `bash scripts/single-page.sh --output-dir <temp>`; the required artifact contents and checks are owned by `CONTRIBUTING.md`.

### Content and version verification

- Lint changed PHP snippets with `php -l` on every supported and override-eligible PHP version defined in `php-standards/SKILL.md`.
- Run runtime probes on every supported and override-eligible PHP version defined in `php-standards/SKILL.md` for version-dependent behavior and deprecation claims.
- Use an ad hoc ignored Composer fixture with current PHPStan, Larastan, PHP CS Fixer, PHPUnit, and Rector versions to execute configuration blocks and examples. Re-verify the `references/toolchain.md` formatter, PHPStan, and Rector blocks. Re-verify the framework analyzer configurations in `references/frameworks/laravel.md`, `references/frameworks/symfony.md`, and `references/frameworks/codeigniter.md` and the GrumPHP example in `references/ci.md` in a temporary Git repository with PHPUnit configured. Run the PHPUnit attribute and data provider examples, re-verify the `phpdoc.md` examples, and run Rector in dry-run mode.
- Verify PHPStan and Psalm claims on executable examples at the stated levels; mark non-executable examples as illustrative.
- Verify framework APIs, support dates, PHP compatibility, and tool package names against official framework and tool sources.

### Framework ownership review

- Universal reference files own universal PHP rules.
- Framework files own framework-specific naming, layout, framework API conventions, and framework-specific configuration, database, testing, tooling, and security details.
- Verify framework precedence and non-overridable rules against `php-standards/SKILL.md`.
- Move framework-specific rules from universal files to the matching framework file.
- Universal files may include framework examples only when the examples are illustrative, add no requirement, and do not contradict the owning framework file.
- Apply the restatement and cross-reference rules owned by `CONTRIBUTING.md` to framework and universal files.
- When an audit adds or changes a universal or framework reference file, create or verify the topic ownership matrix, record it in the current audit file, and check each affected framework file.
- Use skill-use prompts for both universal and framework paths to confirm the owning file loads and no contradictory rule is triggered.

### Third-party trust and supply-chain review

- Prefer official first-party documentation, repositories, release pages, and package vendors.
- For GitHub Actions, verify the repository owner, maintainers, release history, security policy, license, and adoption. Prefer GitHub-owned actions, verified marketplace publishers, or established maintained projects. Reject unverified forks, personal actions with no release history, and floating refs.
- For repository workflows, follow the action-pin rule in `CONTRIBUTING.md`. For skill guidance, verify the action-pinning rule in its owner, `php-standards/references/ci.md`.
- For PHP packages and tools, verify the official Packagist package name and vendor, maintenance status, release cadence, license, security advisories, and transitive dependencies. Check for typosquatting. Pin through `composer.lock` or a verified release artifact.
- For binaries and installers, verify official release URLs and checksums or signatures. Do not recommend `curl | sh`, unofficial mirrors, or unverified download scripts.
- For services and APIs, verify the official domain, ownership, data handling, credentials required, and terms. Do not recommend a service solely because an example or blog mentions it.
- Record the trust evidence and pinning decision in the issue audit notes. If trust cannot be established, select a more established alternative or omit the recommendation.
- Keep the criteria in this guide and issue-specific evidence in the dated audit file.

### Skill validators and link checks

- `agentskills validate php-standards`.
- SkillMD lint in strict mode.
- Link checker over Markdown files. Use the configured CI link-check rules.

### CI jobs and gate

The CI jobs, required checks, and final gate are defined in `CONTRIBUTING.md`.

### Pass criteria and recording

- Every gate applicable to the change passes, or the failure is documented with its cause and resolution.
- Record issue-specific verification results in the audit file. Record reusable gate definitions here.
- Record version-gated, security, and tool-specific claims in the issue audit notes with source, date, and verdict. Every finding must have a source and a resolution.
- Run Git-dependent checks in the repository environment and record their results in the current audit file.

## Verification sources

This list consolidates reusable verification sources for audits of `php-standards`. Issue records reference these sources by URL and state which source verified which claim.

### PHP language, support, and manual

- APCu configuration: https://www.php.net/manual/extensions/apcu.configuration.php
- APCu introduction: https://www.php.net/manual/extensions/book.apcu.php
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
- PHP manual json_encode: https://www.php.net/manual/en/function.json-encode.php
- PHP manual json_validate: https://www.php.net/manual/en/function.json-validate.php
- PHP manual JSON predefined constants: https://www.php.net/manual/en/json.constants.php
- PHP manual mb_check_encoding: https://www.php.net/manual/en/function.mb-check-encoding.php
- libxml entity loader deprecation: https://www.php.net/manual/en/function.libxml-disable-entity-loader.php
- preg_replace(): https://www.php.net/manual/en/function.preg-replace.php
- spl_object_hash(): https://www.php.net/manual/en/function.spl-object-hash.php
- strftime(): https://www.php.net/manual/en/function.strftime.php
- PHP manual strtotime: https://www.php.net/manual/en/function.strtotime.php
- utf8_decode(): https://www.php.net/manual/en/function.utf8-decode.php
- utf8_encode(): https://www.php.net/manual/en/function.utf8-encode.php
- xml_parser_free(): https://www.php.net/manual/en/function.xml-parser-free.php
- chmod(): https://www.php.net/manual/en/function.chmod.php
- hash_hkdf(): https://www.php.net/manual/en/function.hash-hkdf.php
- mkdir(): https://www.php.net/manual/en/function.mkdir.php
- openssl_cipher_key_length(): https://www.php.net/manual/en/function.openssl-cipher-key-length.php
- openssl_encrypt(): https://www.php.net/manual/en/function.openssl-encrypt.php
- random_bytes(): https://www.php.net/manual/en/function.random-bytes.php
- sodium_crypto_aead_xchacha20poly1305_ietf_decrypt(): https://www.php.net/manual/en/function.sodium-crypto-aead-xchacha20poly1305-ietf-decrypt.php
- sodium_crypto_aead_xchacha20poly1305_ietf_encrypt(): https://www.php.net/manual/en/function.sodium-crypto-aead-xchacha20poly1305-ietf-encrypt.php
- sodium_crypto_aead_xchacha20poly1305_ietf_keygen(): https://www.php.net/manual/en/function.sodium-crypto-aead-xchacha20poly1305-ietf-keygen.php
- sodium_crypto_kdf_derive_from_key(): https://www.php.net/manual/en/function.sodium-crypto-kdf-derive-from-key.php
- sodium_memzero(): https://www.php.net/manual/en/function.sodium-memzero.php
- tempnam(): https://www.php.net/manual/en/function.tempnam.php
- tmpfile(): https://www.php.net/manual/en/function.tmpfile.php
- umask(): https://www.php.net/manual/en/function.umask.php
- Sodium installation: https://www.php.net/manual/en/sodium.installation.php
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
- PHP migration guide hubs: https://www.php.net/manual/en/migration81.php, https://www.php.net/manual/en/migration82.php, https://www.php.net/manual/en/migration83.php, https://www.php.net/manual/en/migration84.php, https://www.php.net/manual/en/migration85.php, https://www.php.net/manual/en/migration86.php
- PHP migration guide appendices: https://www.php.net/manual/en/appendices.php
- PHP Override attribute: https://www.php.net/manual/en/class.override.php
- PHP Deprecated attribute: https://www.php.net/manual/en/class.deprecated.php
- PHP NoDiscard attribute: https://www.php.net/manual/en/class.nodiscard.php
- PHP property visibility and asymmetric visibility: https://www.php.net/manual/en/language.oop5.visibility.php
- PHP property hooks: https://www.php.net/manual/en/language.oop5.property-hooks.php
- PHP lazy objects: https://www.php.net/manual/en/language.oop5.lazy-objects.php
- PHP object cloning: https://www.php.net/manual/en/language.oop5.cloning.php
- PHP properties: https://www.php.net/manual/en/language.oop5.properties.php
- PHP class constants: https://www.php.net/manual/en/language.oop5.constants.php
- PHP traits: https://www.php.net/manual/en/language.oop5.traits.php
- PHP variable scope and static variables: https://www.php.net/manual/en/language.variables.scope.php
- PHP functional operators: https://www.php.net/manual/en/language.operators.functional.php
- PHP partial function application: https://www.php.net/manual/en/functions.partial-application.php
- PHP pack: https://www.php.net/manual/en/function.pack.php
- PHP unpack: https://www.php.net/manual/en/function.unpack.php
- PHP request_parse_body: https://www.php.net/manual/en/function.request-parse-body.php
- PHP array_find: https://www.php.net/manual/en/function.array-find.php
- PHP array_find_key: https://www.php.net/manual/en/function.array-find-key.php
- PHP array_any: https://www.php.net/manual/en/function.array-any.php
- PHP array_all: https://www.php.net/manual/en/function.array-all.php
- PHP mb_str_pad: https://www.php.net/manual/en/function.mb-str-pad.php
- PHP mb_trim: https://www.php.net/manual/en/function.mb-trim.php
- PHP fpow: https://www.php.net/manual/en/function.fpow.php
- PHP str_increment: https://www.php.net/manual/en/function.str-increment.php
- PHP str_decrement: https://www.php.net/manual/en/function.str-decrement.php
- PHP RoundingMode: https://www.php.net/manual/en/enum.roundingmode.php

### Composer, Packagist, and PHP extensions

- Composer basic usage: https://getcomposer.org/doc/01-basic-usage.md
- Composer libraries: https://getcomposer.org/doc/02-libraries.md
- Composer schema: https://getcomposer.org/doc/04-schema.md
- Composer config: https://getcomposer.org/doc/06-config.md
- Composer versions: https://getcomposer.org/doc/articles/versions.md
- Composer changelog: https://raw.githubusercontent.com/composer/composer/main/CHANGELOG.md
- PHP extensions manual: https://www.php.net/manual/en/extensions.php
- Packagist security advisories: https://packagist.org/security-advisories/
- Packagist API documentation: https://packagist.org/apidoc

### PHP configuration references

- PHP manual `$_ENV`: https://www.php.net/manual/en/reserved.variables.environment.php
- PHP manual `getenv()`: https://www.php.net/manual/en/function.getenv.php
- PHP manual `variables_order`: https://www.php.net/manual/en/ini.core.php#ini.variables-order
- PHP manual `parse_ini_file()`: https://www.php.net/manual/en/function.parse-ini-file.php
- PHP manual `filter_var()`: https://www.php.net/manual/en/function.filter-var.php
- PHP manual `SensitiveParameter`: https://www.php.net/manual/en/class.sensitiveparameter.php
- PHP manual magic methods and `__debugInfo()`: https://www.php.net/manual/en/language.oop5.magic.php#object.debuginfo
- Laravel 13 configuration documentation: https://github.com/laravel/docs/blob/13.x/configuration.md
- Symfony configuration documentation: https://symfony.com/doc/current/configuration.html
- CodeIgniter 4 configuration documentation: https://codeigniter.com/user_guide/general/configuration.html

### Database and PDO references

- PHP manual PDO error handling: https://www.php.net/manual/en/pdo.error-handling.php
- PHP manual PDO constants: https://www.php.net/manual/en/pdo.constants.php
- PHP manual PDO connections: https://www.php.net/manual/en/pdo.connections.php
- PHP manual PDO transactions: https://www.php.net/manual/en/pdo.transactions.php
- PHP manual PDO prepare: https://www.php.net/manual/en/pdo.prepare.php
- PHP manual PDOStatement fetch: https://www.php.net/manual/en/pdostatement.fetch.php
- PHP manual PDOStatement bindValue: https://www.php.net/manual/en/pdostatement.bindvalue.php
- PHP manual PDOStatement execute: https://www.php.net/manual/en/pdostatement.execute.php
- Laravel 13 queries: https://github.com/laravel/docs/blob/13.x/queries.md
- Laravel 13 migrations: https://github.com/laravel/docs/blob/13.x/migrations.md
- Doctrine ORM transactions and concurrency: https://www.doctrine-project.org/projects/doctrine-orm/en/current/reference/transactions-and-concurrency.html
- Doctrine DBAL transactions: https://www.doctrine-project.org/projects/doctrine-dbal/en/current/reference/transactions.html
- Doctrine Migrations introduction: https://www.doctrine-project.org/projects/doctrine-migrations/en/current/reference/introduction.html
- Symfony Doctrine documentation: https://symfony.com/doc/current/doctrine.html
- CodeIgniter 4 Models: https://codeigniter.com/user_guide/models/model.html
- CodeIgniter 4 Query Builder: https://codeigniter.com/user_guide/database/query_builder.html
- CodeIgniter 4 transactions: https://codeigniter.com/user_guide/database/transactions.html
- CodeIgniter 4 migrations: https://codeigniter.com/user_guide/dbmgmt/migration.html

### HTTP client references

- PHP-FIG PSR-18 HTTP Client: https://www.php-fig.org/psr/psr-18/
- PHP-FIG PSR-7 HTTP message interfaces: https://www.php-fig.org/psr/psr-7/
- PHP-FIG PSR-17 HTTP factories: https://www.php-fig.org/psr/psr-17/
- PSR-18 ClientInterface source: https://raw.githubusercontent.com/php-fig/http-client/master/src/ClientInterface.php
- PSR-7 RequestInterface source: https://raw.githubusercontent.com/php-fig/http-message/master/src/RequestInterface.php
- PSR-17 RequestFactoryInterface source: https://raw.githubusercontent.com/php-fig/http-factory/master/src/RequestFactoryInterface.php
- PHP manual `curl_setopt()`: https://www.php.net/manual/en/function.curl-setopt.php
- PHP manual HTTP context options: https://www.php.net/manual/en/context.http.php
- PHP manual SSL context options: https://www.php.net/manual/en/context.ssl.php
- libcurl `CURLOPT_SSL_VERIFYHOST`: https://curl.se/libcurl/c/CURLOPT_SSL_VERIFYHOST.html
- libcurl `CURLOPT_TIMEOUT`: https://curl.se/libcurl/c/CURLOPT_TIMEOUT.html
- Guzzle request options: https://docs.guzzlephp.org/en/stable/request-options.html
- Guzzle 8.9.1 Client source: https://raw.githubusercontent.com/guzzle/guzzle/8.9.1/src/Client.php
- Guzzle 8.9.1 RequestOptions source: https://raw.githubusercontent.com/guzzle/guzzle/8.9.1/src/RequestOptions.php
- Guzzle 8.9.1 RedirectMiddleware source: https://raw.githubusercontent.com/guzzle/guzzle/8.9.1/src/RedirectMiddleware.php
- Guzzle 8.9.1 Middleware source: https://raw.githubusercontent.com/guzzle/guzzle/8.9.1/src/Middleware.php
- OWASP Server Side Request Forgery Prevention Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html

### Operating system and filesystem references

- Windows access control lists: https://learn.microsoft.com/en-us/windows/win32/secauthz/access-control-lists

### PSR, PER, and PHPDoc standards

- PHP-FIG repository tags: https://github.com/php-fig/per-coding-style/tags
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

### Observability, logging, and tracing references

- Monolog 3.14 `JsonFormatter`: https://raw.githubusercontent.com/Seldaek/monolog/3.14.0/src/Monolog/Formatter/JsonFormatter.php
- Monolog 3.14 `PsrLogMessageProcessor`: https://raw.githubusercontent.com/Seldaek/monolog/3.14.0/src/Monolog/Processor/PsrLogMessageProcessor.php
- Monolog 3.14 `Level`: https://raw.githubusercontent.com/Seldaek/monolog/3.14.0/src/Monolog/Level.php
- Monolog 3.14 `Logger`: https://raw.githubusercontent.com/Seldaek/monolog/3.14.0/src/Monolog/Logger.php
- Monolog 3.5.0 `WithMonologChannel`: https://raw.githubusercontent.com/Seldaek/monolog/3.5.0/src/Monolog/Attribute/WithMonologChannel.php
- Monolog Packagist metadata: https://repo.packagist.org/p2/monolog/monolog.json
- OpenTelemetry PHP overview: https://opentelemetry.io/docs/languages/php/
- OpenTelemetry PHP getting started: https://opentelemetry.io/docs/languages/php/getting-started/
- OpenTelemetry PHP instrumentation: https://opentelemetry.io/docs/languages/php/instrumentation/
- OpenTelemetry PHP libraries: https://opentelemetry.io/docs/languages/php/libraries/
- OpenTelemetry API metadata: https://repo.packagist.org/p2/open-telemetry/api.json
- OpenTelemetry SDK metadata: https://repo.packagist.org/p2/open-telemetry/sdk.json
- OpenTelemetry OTLP exporter metadata: https://repo.packagist.org/p2/open-telemetry/exporter-otlp.json
- OpenTelemetry context metadata: https://repo.packagist.org/p2/open-telemetry/context.json
- OpenTelemetry project repository: https://github.com/open-telemetry/opentelemetry-php

### Portability and runtime capability references

- PHP predefined constants: https://www.php.net/manual/en/reserved.constants.php
- PHP directory constants: https://www.php.net/manual/en/dir.constants.php
- `extension_loaded()`: https://www.php.net/manual/en/function.extension-loaded.php
- `function_exists()`: https://www.php.net/manual/en/function.function-exists.php
- `defined()`: https://www.php.net/manual/en/function.defined.php
- `class_exists()`: https://www.php.net/manual/en/function.class-exists.php
- `interface_exists()`: https://www.php.net/manual/en/function.interface-exists.php
- `trait_exists()`: https://www.php.net/manual/en/function.trait-exists.php
- `enum_exists()`: https://www.php.net/manual/en/function.enum-exists.php
- `sys_get_temp_dir()`: https://www.php.net/manual/en/function.sys-get-temp-dir.php
- `php_uname()`: https://www.php.net/manual/en/function.php-uname.php
- PHP core `php.ini` directives: https://www.php.net/manual/en/ini.core.php
- `pcntl` installation: https://www.php.net/manual/en/pcntl.installation.php
- `posix` installation: https://www.php.net/manual/en/posix.installation.php
- Composer `check-platform-reqs`: https://getcomposer.org/doc/03-cli.md#check-platform-reqs

### CLI application references

- PHP manual CLI usage: https://www.php.net/manual/en/features.commandline.php
- PHP manual CLI I/O streams: https://www.php.net/manual/en/features.commandline.io-streams.php
- `getopt()`: https://www.php.net/manual/en/function.getopt.php
- `exit()`: https://www.php.net/manual/en/function.exit.php
- `pcntl_signal()`: https://www.php.net/manual/en/function.pcntl-signal.php
- `pcntl_async_signals()`: https://www.php.net/manual/en/function.pcntl-async-signals.php
- Symfony Console commands: https://symfony.com/doc/current/console.html
- Symfony Console Packagist metadata: https://repo.packagist.org/p2/symfony/console.json
- Laravel 12 Artisan documentation: https://raw.githubusercontent.com/laravel/docs/12.x/artisan.md
- Laravel 13 Artisan documentation: https://raw.githubusercontent.com/laravel/docs/13.x/artisan.md
- Laravel 12 console testing documentation: https://raw.githubusercontent.com/laravel/docs/12.x/console-tests.md
- Laravel 13 console testing documentation: https://raw.githubusercontent.com/laravel/docs/13.x/console-tests.md
- CodeIgniter Spark commands: https://codeigniter.com/user_guide/cli/cli_commands.html
- CodeIgniter CLI signals: https://codeigniter.com/user_guide/cli/cli_signals.html
- CodeIgniter CLI testing: https://codeigniter.com/user_guide/testing/cli.html

### PHP tooling, testing, and static analysis

- PHP CS Fixer PHP 8.3 migration set: https://cs.symfony.com/doc/ruleSets/PHP8x3Migration.html
- PHP CS Fixer rule sets: https://cs.symfony.com/doc/ruleSets/index.html
- PHP CS Fixer `indentation_type` rule: https://cs.symfony.com/doc/rules/whitespace/indentation_type.html
- PHP CS Fixer whitespace configuration source: https://raw.githubusercontent.com/PHP-CS-Fixer/PHP-CS-Fixer/master/src/WhitespacesFixerConfig.php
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
- Laravel 12 HTTP client documentation: https://github.com/laravel/docs/blob/12.x/http-client.md
- Laravel 13 HTTP client documentation: https://github.com/laravel/docs/blob/13.x/http-client.md
- Laravel 12 logging documentation: https://raw.githubusercontent.com/laravel/docs/12.x/logging.md
- Laravel 13 logging documentation: https://raw.githubusercontent.com/laravel/docs/13.x/logging.md
- Laravel 12 `Application`: https://raw.githubusercontent.com/laravel/framework/12.x/src/Illuminate/Foundation/Application.php
- Laravel 13 `Application`: https://raw.githubusercontent.com/laravel/framework/13.x/src/Illuminate/Foundation/Application.php
- Laravel 12 `LogManager`: https://raw.githubusercontent.com/laravel/framework/12.x/src/Illuminate/Log/LogManager.php
- Laravel 13 `LogManager`: https://raw.githubusercontent.com/laravel/framework/13.x/src/Illuminate/Log/LogManager.php
- Laravel 12 `Logger`: https://raw.githubusercontent.com/laravel/framework/12.x/src/Illuminate/Log/Logger.php
- Laravel 13 `Logger`: https://raw.githubusercontent.com/laravel/framework/13.x/src/Illuminate/Log/Logger.php
- Laravel 12 `Log` facade: https://raw.githubusercontent.com/laravel/framework/12.x/src/Illuminate/Support/Facades/Log.php
- Laravel 13 `Log` facade: https://raw.githubusercontent.com/laravel/framework/13.x/src/Illuminate/Support/Facades/Log.php
- Laravel 12 HTTP client pending request: https://raw.githubusercontent.com/laravel/framework/12.x/src/Illuminate/Http/Client/PendingRequest.php
- Laravel 13 HTTP client pending request: https://raw.githubusercontent.com/laravel/framework/13.x/src/Illuminate/Http/Client/PendingRequest.php
- Laravel 12 HTTP client factory: https://raw.githubusercontent.com/laravel/framework/12.x/src/Illuminate/Http/Client/Factory.php
- Laravel 13 HTTP client factory: https://raw.githubusercontent.com/laravel/framework/13.x/src/Illuminate/Http/Client/Factory.php
- Laravel 12 request source: https://raw.githubusercontent.com/laravel/framework/12.x/src/Illuminate/Http/Request.php
- Laravel 13 request source: https://raw.githubusercontent.com/laravel/framework/13.x/src/Illuminate/Http/Request.php
- Laravel 12 JSON resource source: https://raw.githubusercontent.com/laravel/framework/12.x/src/Illuminate/Http/Resources/Json/JsonResource.php
- Laravel 13 JSON resource source: https://raw.githubusercontent.com/laravel/framework/13.x/src/Illuminate/Http/Resources/Json/JsonResource.php
- Carbon 2.x converter source: https://raw.githubusercontent.com/briannesbitt/Carbon/2.x/src/Carbon/Traits/Converter.php
- Carbon 3.x converter source: https://raw.githubusercontent.com/briannesbitt/Carbon/3.x/src/Carbon/Traits/Converter.php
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
- Laravel 13 Composer constraints: https://raw.githubusercontent.com/laravel/framework/v13.0.0/composer.json
- Laravel 12 Composer constraints: https://raw.githubusercontent.com/laravel/framework/v12.0.0/composer.json
- https://raw.githubusercontent.com/laravel/framework/v12.4.0/src/Illuminate/Database/Eloquent/Attributes/Scope.php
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
- Symfony releases JSON: https://symfony.com/releases.json
- Symfony 7.4 HTTP client documentation: https://symfony.com/doc/7.4/http_client.html
- Symfony 7.4 framework HTTP client configuration reference: https://symfony.com/doc/7.4/reference/configuration/framework.html
- Symfony HttpClient 6.4 interface defaults: https://raw.githubusercontent.com/symfony/symfony/6.4/src/Symfony/Contracts/HttpClient/HttpClientInterface.php
- Symfony HttpClient 7.4 interface defaults: https://raw.githubusercontent.com/symfony/symfony/7.4/src/Symfony/Contracts/HttpClient/HttpClientInterface.php
- Symfony HttpClient 8.1 interface defaults: https://raw.githubusercontent.com/symfony/symfony/8.1/src/Symfony/Contracts/HttpClient/HttpClientInterface.php
- Symfony HttpClient 8.2 interface defaults: https://raw.githubusercontent.com/symfony/symfony/8.2/src/Symfony/Contracts/HttpClient/HttpClientInterface.php
- Symfony HttpClient 7.4 `NoPrivateNetworkHttpClient`: https://raw.githubusercontent.com/symfony/symfony/7.4/src/Symfony/Component/HttpClient/NoPrivateNetworkHttpClient.php
- Symfony HttpClient 7.4 `RetryableHttpClient`: https://raw.githubusercontent.com/symfony/symfony/7.4/src/Symfony/Component/HttpClient/RetryableHttpClient.php
- Symfony HttpClient 7.4 `Psr18Client`: https://raw.githubusercontent.com/symfony/symfony/7.4/src/Symfony/Component/HttpClient/Psr18Client.php
- Symfony 7.4 controller documentation: https://symfony.com/doc/7.4/controller.html
- Symfony 7.4 serializer documentation: https://symfony.com/doc/7.4/serializer.html
- Symfony 6.4 `AbstractController`: https://raw.githubusercontent.com/symfony/symfony/6.4/src/Symfony/Bundle/FrameworkBundle/Controller/AbstractController.php
- Symfony 7.4 `AbstractController`: https://raw.githubusercontent.com/symfony/symfony/7.4/src/Symfony/Bundle/FrameworkBundle/Controller/AbstractController.php
- Symfony 8.1 `AbstractController`: https://raw.githubusercontent.com/symfony/symfony/8.1/src/Symfony/Bundle/FrameworkBundle/Controller/AbstractController.php
- Symfony 8.2 `AbstractController`: https://raw.githubusercontent.com/symfony/symfony/8.2/src/Symfony/Bundle/FrameworkBundle/Controller/AbstractController.php
- Symfony 7.4 `JsonResponse`: https://raw.githubusercontent.com/symfony/symfony/7.4/src/Symfony/Component/HttpFoundation/JsonResponse.php
- Symfony 7.4 `MapRequestPayload`: https://raw.githubusercontent.com/symfony/symfony/7.4/src/Symfony/Component/HttpKernel/Attribute/MapRequestPayload.php
- Symfony 7.4 serializer `Context`: https://raw.githubusercontent.com/symfony/symfony/7.4/src/Symfony/Component/Serializer/Attribute/Context.php
- Symfony 7.4 serializer `Groups`: https://raw.githubusercontent.com/symfony/symfony/7.4/src/Symfony/Component/Serializer/Attribute/Groups.php
- Symfony 7.4 serializer `Ignore`: https://raw.githubusercontent.com/symfony/symfony/7.4/src/Symfony/Component/Serializer/Attribute/Ignore.php
- Symfony 7.4 `DateTimeNormalizer`: https://raw.githubusercontent.com/symfony/symfony/7.4/src/Symfony/Component/Serializer/Normalizer/DateTimeNormalizer.php
- Symfony 7.4 logging documentation: https://symfony.com/doc/7.4/logging.html
- Symfony 6.4 `Logger`: https://raw.githubusercontent.com/symfony/symfony/6.4/src/Symfony/Component/HttpKernel/Log/Logger.php
- Symfony 7.4 `Logger`: https://raw.githubusercontent.com/symfony/symfony/7.4/src/Symfony/Component/HttpKernel/Log/Logger.php
- Symfony 8.1 `Logger`: https://raw.githubusercontent.com/symfony/symfony/8.1/src/Symfony/Component/HttpKernel/Log/Logger.php
- Symfony 8.2 `Logger`: https://raw.githubusercontent.com/symfony/symfony/8.2/src/Symfony/Component/HttpKernel/Log/Logger.php
- Symfony 6.4 `ConsoleLogger`: https://raw.githubusercontent.com/symfony/symfony/6.4/src/Symfony/Component/Console/Logger/ConsoleLogger.php
- Symfony 7.4 `ConsoleLogger`: https://raw.githubusercontent.com/symfony/symfony/7.4/src/Symfony/Component/Console/Logger/ConsoleLogger.php
- Symfony 8.1 `ConsoleLogger`: https://raw.githubusercontent.com/symfony/symfony/8.1/src/Symfony/Component/Console/Logger/ConsoleLogger.php
- Symfony 8.2 `ConsoleLogger`: https://raw.githubusercontent.com/symfony/symfony/8.2/src/Symfony/Component/Console/Logger/ConsoleLogger.php
- MonologBundle 3.11.3 configuration: https://raw.githubusercontent.com/symfony/monolog-bundle/v3.11.3/config/monolog.php
- MonologBundle 4.1.0 configuration: https://raw.githubusercontent.com/symfony/monolog-bundle/v4.1.0/config/monolog.php
- MonologBundle metadata: https://repo.packagist.org/p2/symfony/monolog-bundle.json

### CodeIgniter

- CodeIgniter 4.7.7 changelog: https://codeigniter.com/user_guide/changelogs/v4.7.7.html
- CodeIgniter 4.7.7 release: https://github.com/codeigniter4/CodeIgniter4/releases/tag/v4.7.7
- https://codeigniter.com/user_guide/cli/spark_commands.html
- Documentation pages: https://codeigniter.com/user_guide/concepts/services.html
- https://codeigniter.com/user_guide/incoming/filters.html
- CodeIgniter server requirements: https://codeigniter.com/user_guide/intro/requirements.html
- https://codeigniter.com/user_guide/libraries/security.html
- https://codeigniter.com/user_guide/libraries/sessions.html
- https://codeigniter.com/user_guide/libraries/uploaded_files.html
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
- CodeIgniter 4.7.7 changelog source: https://raw.githubusercontent.com/codeigniter4/CodeIgniter4/v4.7.7/CHANGELOG.md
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
- CodeIgniter 4 CURLRequest documentation: https://codeigniter.com/user_guide/libraries/curlrequest.html
- CodeIgniter 4.7.7 CURLRequest source: https://raw.githubusercontent.com/codeigniter4/CodeIgniter4/v4.7.7/system/HTTP/CURLRequest.php
- CodeIgniter 4.7.7 CURLRequest config: https://raw.githubusercontent.com/codeigniter4/CodeIgniter4/v4.7.7/app/Config/CURLRequest.php
- CodeIgniter 4.7.7 Services source: https://raw.githubusercontent.com/codeigniter4/CodeIgniter4/v4.7.7/system/Config/Services.php
- CodeIgniter 4.1.6 `JSONFormatter`: https://raw.githubusercontent.com/codeigniter4/CodeIgniter4/v4.1.6/system/Format/JSONFormatter.php
- CodeIgniter 4.7.7 `JSONFormatter`: https://raw.githubusercontent.com/codeigniter4/CodeIgniter4/v4.7.7/system/Format/JSONFormatter.php
- CodeIgniter 4.7.7 `ResponseTrait`: https://raw.githubusercontent.com/codeigniter4/CodeIgniter4/v4.7.7/system/HTTP/ResponseTrait.php
- CodeIgniter 4.7.7 `IncomingRequest`: https://raw.githubusercontent.com/codeigniter4/CodeIgniter4/v4.7.7/system/HTTP/IncomingRequest.php
- CodeIgniter 4.7.7 `Config\Format`: https://raw.githubusercontent.com/codeigniter4/CodeIgniter4/v4.7.7/app/Config/Format.php
- CodeIgniter 4.1.6 `Logger`: https://raw.githubusercontent.com/codeigniter4/CodeIgniter4/v4.1.6/system/Log/Logger.php
- CodeIgniter 4.7.7 `Logger`: https://raw.githubusercontent.com/codeigniter4/CodeIgniter4/v4.7.7/system/Log/Logger.php
- CodeIgniter 4.7.7 `Common`: https://raw.githubusercontent.com/codeigniter4/CodeIgniter4/v4.7.7/system/Common.php
- CodeIgniter 4.1.6 `Config\Logger`: https://raw.githubusercontent.com/codeigniter4/CodeIgniter4/v4.1.6/app/Config/Logger.php
- CodeIgniter 4.7.7 `Config\Logger`: https://raw.githubusercontent.com/codeigniter4/CodeIgniter4/v4.7.7/app/Config/Logger.php
- CodeIgniter 4.7.7 `FileHandler`: https://raw.githubusercontent.com/codeigniter4/CodeIgniter4/v4.7.7/system/Log/Handlers/FileHandler.php

### Repository, GitHub, and workflow references

- actions/checkout: https://github.com/actions/checkout
- actions/checkout releases: https://github.com/actions/checkout/releases
- actionlint: https://github.com/rhysd/actionlint
- CaptainHook: https://github.com/captainhook-git/captainhook
- Composer CLI: https://getcomposer.org/doc/03-cli.md
- Dependabot configuration options: https://docs.github.com/en/code-security/reference/supply-chain-security/dependabot-options-reference
- GitHub Actions permissions: https://docs.github.com/en/actions/tutorials/authenticate-with-github_token
- GitHub Actions workflow syntax: https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax
- GrumPHP commands: https://github.com/phpro/grumphp/blob/v2.x/doc/commands.md
- shivammathur/setup-php: https://github.com/shivammathur/setup-php
- softprops/action-gh-release: https://github.com/softprops/action-gh-release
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
- A recommended action, package, tool, or service changes owner, release channel, security policy, or maintenance status.
- A universal or framework reference file is added or changes topic ownership.
- Installed `skill-creator` or `skill-auditor` guidance changes; run the skill quality baseline audit again.
- A new audit starts; create a dated audit file and add it to the audit history table.
