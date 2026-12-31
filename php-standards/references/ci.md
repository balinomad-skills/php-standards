# CI/CD and pre-commit

This file owns CI/CD workflows, pre-commit hooks, dependency update workflow and configuration execution, and release workflows for PHP projects. For tool versions and configuration, see `references/toolchain.md`. For test design and coverage targets, see `references/testing.md`. For dependency vulnerability and remediation policy, see `references/security.md`. For package selection and dependency hygiene policy, see `references/packages.md`.

This file covers PHP-specific CI requirements. Use the project's existing CI system; the examples use GitHub Actions. GitHub Actions keys such as `permissions`, `concurrency`, `timeout-minutes`, and `pull_request_target` are examples, not portable syntax. Apply the same PHP requirements and safeguards in GitLab CI, Jenkins, or another CI system, and use that system's syntax instead of copying GitHub Actions syntax.

## CI system-neutral PHP requirements

- Build the test matrix from the project's declared PHP support range, including the minimum and maximum supported versions.
- Install the PHP extensions required by `composer.json`.
- Install dependencies from `composer.lock`, validate the Composer files, and audit locked dependencies.
- Run PHP CS Fixer, PHPStan, and PHPUnit; collect coverage on one job.
- Run the same checks in pre-commit hooks and CI.
- Pin PHP tool versions and CI dependencies.
- Keep CI credentials least-privileged and keep secrets out of untrusted pull request jobs.
- Gate release artifacts on the test gate.

## Workflow security and structure

- Grant the CI job token only the permissions required by each job. In GitHub Actions, set `permissions: contents: read` at workflow level and grant `contents: write` or `security-events: write` only to jobs that need them.
- Pin every CI dependency. In GitHub Actions, pin third-party actions to a full release tag, for example `actions/checkout@v7.0.1`. Never use `latest`, a branch name, or a floating major tag. A full release tag is mutable because the owner can move it to a different commit. For stricter security, pin to a full commit SHA with a comment showing the full release tag, for example `actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1  # v7.0.1`. Use the full release tag when human readability is preferred. Keep a stricter existing project pin policy when one exists.
- Pin tool versions through `composer.lock`, setup inputs, or explicit version commands. Do not rely on runner defaults for Composer, PHPUnit, PHPStan, or PHP CS Fixer.
- Set a timeout on every job. In GitHub Actions, use `timeout-minutes`.
- Cancel superseded test and lint runs, but do not cancel an in-progress release. In GitHub Actions, use `concurrency` with `cancel-in-progress: true` for test workflows and `false` for release workflows.
- Do not expose secrets to untrusted pull request code. In GitHub Actions, use `pull_request`, not `pull_request_target`, for pull requests from forks.
- Do not bypass required checks with `--no-verify` or by merging with failing jobs.

GitHub Actions example:

```yaml
permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@v7.0.1
```

## PHP version matrix

Build the matrix from the project's declared supported PHP range. Include the minimum and maximum supported versions. If the project supports PHP 8.1 or 8.2 overrides, include them and use tool versions compatible with those PHP versions; see the compatibility table in `references/toolchain.md`.

- Do not cancel the remaining matrix jobs when one PHP version fails. In GitHub Actions, set `fail-fast: false`.
- Install the PHP extensions required by `composer.json` (`ext-*` requirements) through the CI system's PHP setup mechanism or container image.
- Ensure the committed `composer.lock` and dev tool versions install on every matrix version. If the lock file cannot support the minimum version, add a dedicated lowest-dependency job with `composer update --prefer-lowest --prefer-stable` instead of weakening the normal lock-file job.
- Collect coverage on one matrix entry, not on every entry. Use PCOV or Xdebug only in the coverage job.
- Use the active framework file for framework-specific test commands. The generic examples use `vendor/bin/phpunit`.

GitHub Actions matrix example:

```yaml
strategy:
  fail-fast: false
  matrix:
    php: ["8.3", "8.4", "8.5", "8.6"]
```

## Composer and quality checks

Run these checks after installing dependencies from the committed lock file:

```bash
composer install --no-progress --prefer-dist --no-interaction
composer validate --strict
composer audit
vendor/bin/php-cs-fixer fix --dry-run --diff
vendor/bin/phpstan analyse --error-format=github
vendor/bin/phpunit --fail-on-deprecation
```

- `composer validate --strict` checks `composer.json` and verifies that `composer.lock` is current. Add `--no-check-publish` only for projects not intended for Packagist when publish-specific warnings are irrelevant.
- `composer audit` checks installed dependencies for known vulnerabilities; after `composer install` from the lock file, these match the locked dependency set. Use `--locked` to audit the lock file directly without an installed `vendor/` directory. See `references/security.md` for the dependency vulnerability policy.
- Use `composer install` from the committed lock file in CI. Do not run `composer update` in the normal test job.
- Use `--error-format=github` with GitHub Actions annotations; use the project's CI annotation format otherwise.
- Use `--fail-on-deprecation` only when the project's PHPUnit version supports it; see `references/testing.md` for PHPUnit deprecation-failure behavior and configuration.
- Collect coverage with PCOV or Xdebug on one job and upload the report there.

## Pre-commit hooks

Use the project's existing hook manager. Run the same formatting, static analysis, and fast tests before commit that CI runs. Pre-commit hooks are fast feedback; CI remains the required gate.

Pin hook manager and hook tool versions through `composer.lock` or the hook configuration. Do not use a local `.git/hooks/pre-commit` script as the shared project convention; it is not committed or shared across clones.

GrumPHP example:

```yaml
# grumphp.yml
grumphp:
  tasks:
    phpcsfixer: ~
    phpstan: ~
    phpunit: ~
```

CaptainHook example:

```json
{
  "pre-commit": {
    "enabled": true,
    "actions": [
      { "action": "vendor/bin/php-cs-fixer fix --dry-run --diff" },
      { "action": "vendor/bin/phpstan analyse" },
      { "action": "vendor/bin/phpunit --no-coverage" }
    ]
  }
}
```

Install the hooks with the project's hook manager command, for example `vendor/bin/grumphp git:init` or `vendor/bin/captainhook install`. `pre-commit` is an alternative when the project already uses it.

## Example GitHub Actions workflow

```yaml
name: CI

on:
  push:
  pull_request:
  workflow_call:

permissions:
  contents: read

concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true

jobs:
  tests:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    strategy:
      fail-fast: false
      matrix:
        php: ["8.3", "8.4", "8.5", "8.6"]
    steps:
      - uses: actions/checkout@v7.0.1
      - uses: shivammathur/setup-php@2.41.0
        with:
          php-version: ${{ matrix.php }}
          extensions: mbstring, intl
          coverage: none
      - run: composer install --no-progress --prefer-dist --no-interaction
      - run: composer validate --strict
      - run: composer audit
      - run: vendor/bin/php-cs-fixer fix --dry-run --diff
      - run: vendor/bin/phpstan analyse --error-format=github
      - run: vendor/bin/phpunit --fail-on-deprecation

  coverage:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@v7.0.1
      - uses: shivammathur/setup-php@2.41.0
        with:
          php-version: "8.6"
          extensions: mbstring, intl
          coverage: pcov
      - run: composer install --no-progress --prefer-dist --no-interaction
      - run: vendor/bin/phpunit --coverage-clover coverage.xml
```

## Release workflows

Use a separate tag-triggered workflow for releases. Gate the release job on the CI workflow or all test jobs. Grant repository write permission only to the release job; in GitHub Actions, set job-level `permissions: contents: write`.

- For a Composer library, push a version tag and let Packagist publish the package. A GitHub release asset is optional.
- For an application or PHAR, build the artifact in CI after the test gate, verify its contents, and attach it to the release in the project's CI system. The GitHub Actions example attaches it to a GitHub release.
- Use `composer install --no-dev --optimize-autoloader` and `composer check-platform-reqs --no-dev` when building a production artifact.
- Do not run deployment jobs from pull request workflows. Keep deployment credentials in protected environments or repository secrets available only to trusted refs.

GitHub Actions release workflow example:

```yaml
name: Release

on:
  push:
    tags: ["v[0-9]+.[0-9]+.[0-9]+"]

permissions:
  contents: read

jobs:
  tests:
    uses: ./.github/workflows/ci.yml

  release:
    needs: [tests]
    runs-on: ubuntu-latest
    timeout-minutes: 15
    permissions:
      contents: write
    steps:
      - uses: actions/checkout@v7.0.1
      - name: Build release artifact
        # Replace scripts/build-release.sh with the project's artifact build command.
        run: bash scripts/build-release.sh
      - uses: softprops/action-gh-release@v3.0.6
        with:
          files: dist/release.zip
```

## Dependency updates

For dependency update and remediation policy, including whether to use automated updates, see `references/security.md`. Configure and run the chosen update automation in CI; Dependabot is GitHub-specific, so use Renovate when the project uses another CI system or needs multi-platform updates.

GitHub Dependabot example:

```yaml
# .github/dependabot.yml
version: 2
updates:
  - package-ecosystem: composer
    directory: "/"
    schedule:
      interval: weekly
    groups:
      minor-patch:
        update-types: [minor, patch]
  - package-ecosystem: github-actions
    directory: "/"
    schedule:
      interval: monthly
```

## Common CI mistakes

| Mistake                                  | Fix                                                                                                                                                               |
| ---------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Excess token permissions                 | Grant only the permissions each job needs; in GitHub Actions, set `contents: read` at workflow level                                                              |
| Floating CI dependency references        | Pin actions to full release tags, or to full commit SHAs with a comment showing the full release tag; pin tools and container images to exact versions or digests |
| Missing PHP extensions                   | Install `ext-*` requirements from `composer.json` through the CI setup mechanism or container image                                                               |
| `composer update` in CI                  | Use `composer install` from the committed lock file                                                                                                               |
| Lock file incompatible with a matrix     | Verify lock compatibility or add a dedicated `composer update --prefer-lowest` job                                                                                |
| Missing `composer validate` or audit     | Run `composer validate --strict` and `composer audit`                                                                                                             |
| Testing only one PHP version             | Test the minimum and maximum supported PHP versions, plus required overrides                                                                                      |
| Coverage on every matrix entry           | Collect coverage on one job only                                                                                                                                  |
| Cancelling the matrix on first failure   | Let all matrix jobs finish; in GitHub Actions, set `fail-fast: false`                                                                                             |
| Missing job timeouts                     | Set a timeout on every job; in GitHub Actions, use `timeout-minutes`                                                                                              |
| Untrusted pull request code with secrets | Do not expose secrets to fork pull requests; in GitHub Actions, use `pull_request`, not `pull_request_target`                                                     |
| Ignoring deprecations                    | Fail tests on deprecations when supported and keep deprecation handling configured                                                                                |
| Bypassing hooks or checks                | Run the same checks locally and in CI; do not bypass required checks                                                                                              |
