# Package and Dependency Selection

This file owns package evaluation, license review, abandoned-package handling, the Composer plugin allowlist, and dependency hygiene policy for PHP projects. For the Composer command reference and tool configuration, see `references/toolchain.md`. For `composer.json`, `composer.lock`, and `vendor/` layout rules, see `references/project-structure.md`. For CI execution, see `references/ci.md`. For vulnerability auditing and dependency update automation policy, see `references/security.md`.

## Standard library and extensions first

Prefer PHP built-in functions, SPL, and bundled extensions before adding a package. Common examples where PHP built-ins or bundled extensions are sufficient:

- Date and time: `DateTimeImmutable`, `DateInterval`, `DateTimeZone`
- JSON: `json_encode` and `json_decode`
- Random bytes: `random_bytes`
- Password hashing: `password_hash` and `password_verify`
- Database access: `PDO` with a driver extension
- Regular expressions: `preg_*`
- Data structures: SPL classes such as `SplStack`, `SplQueue`, `SplHeap`, `SplFixedArray`, `SplObjectStorage`, and `ArrayObject`
- Validation and filtering: `filter_var`

Require the `ext-*` packages the project actually uses in `composer.json`. `PDO` requires a driver extension such as `ext-pdo_mysql` or `ext-pdo_pgsql`; always-enabled extensions such as `json` do not need an `ext-*` requirement. Verify available extensions with `composer show --platform` and `composer check-platform-reqs`, and in CI.

For cryptography and password hashing, see `references/security.md`.

## Choosing third-party packages

When a third-party package is genuinely required, evaluate it against these criteria:

- **Identity**: Verify the official Packagist vendor and package name and check for typosquatting.
- **Maintenance**: Evaluate maintenance through release history, commit activity, issue responsiveness, supported PHP versions, abandonment status, and release cadence.
- **License**: Evaluate license compatibility with `composer licenses --locked` and review copyleft obligations.
- **Dependency footprint**: Inspect the direct and transitive dependency footprint with `composer show --tree` in a scratch fixture or with Packagist metadata before adoption.
- **Vulnerability history**: Check vulnerability history with `composer audit` after adoption and the Packagist security advisories before adoption.
- **Quality and compatibility**: Evaluate adoption, documentation, tests, security policy, and PHP compatibility.

Prefer stable releases and packages with clear maintenance ownership. For the PHP compatibility of recommended tools and packages, see the compatibility table in `references/toolchain.md`.

## Dependency hygiene

- Follow `references/project-structure.md` for the `composer.lock` and `vendor/` layout rule.
- Use `composer install` from the lock file for CI and production; see `references/ci.md` for CI execution. Use `composer update` deliberately and review the lock-file diff.
- Keep `minimum-stability` at its default `stable`; do not lower it without a deliberate prerelease policy. If the project lowers `minimum-stability`, set `prefer-stable: true`.
- Avoid development branch constraints such as `dev-main` and unbounded `*` constraints in production requirements.
- Use `composer show --tree`, `composer why`, `composer depends`, and `composer prohibits` to inspect transitive dependencies and conflicts. Remove unused packages with `composer remove`. Keep production packages in `require` and development tools in `require-dev`.
- Run `composer validate --strict`, `composer audit`, `composer outdated --strict`, and `composer licenses --locked` as applicable. `composer audit` and Dependabot or Renovate policy are owned by `references/security.md`; `references/ci.md` owns CI execution of the checks.
- Version gates: `composer audit` requires Composer 2.4.0 or newer; `composer audit --abandoned` requires 2.8.0 or newer; `composer licenses --locked` requires 2.9.0 or newer. Use Composer 2.9.0 or newer as the documented baseline. On older Composer versions, use `composer licenses` after install and upgrade Composer before relying on `--locked` or `--abandoned`.
- Review Composer scripts and plugins; configure `config.allow-plugins` as an explicit package-pattern allowlist and never set it to `true`.
- Treat abandoned packages as a risk. For new projects, fail on abandoned packages with `composer audit --abandoned=fail`. For legacy projects, document the accepted risk and use `composer audit --abandoned=report`, or the matching ignore config (`policy.abandoned.ignore` on Composer 2.10+, `audit.ignore-abandoned` on Composer 2.9.x), with an owner and review date. Composer 2.7 changed the default abandoned-package audit behavior to fail; Composer 2.10+ introduced `policy.abandoned.audit` and deprecated `audit.*` config keys.

## Common dependency mistakes

| Mistake                                                      | Fix                                                                                                                            |
| ------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------ |
| Adding a package before checking PHP built-ins or extensions | Check PHP built-ins, SPL, and bundled extensions first, then require any needed `ext-*` packages.                              |
| Committing `vendor/` or ignoring `composer.lock`             | Commit `composer.lock` and ignore `vendor/`; see `references/project-structure.md`.                                            |
| Running `composer update` in CI or production                | Use `composer install` from the committed lock file; see `references/ci.md`.                                                   |
| Ignoring `composer audit`, abandoned packages, or licenses   | Run `composer audit`, fail or document accepted abandoned-package risk, and review licenses with `composer licenses --locked`. |
| Allowing all Composer plugins or unreviewed scripts          | Review scripts and configure `config.allow-plugins` as an explicit package-pattern allowlist; never set it to `true`.          |
| Using unbounded or development version constraints           | Use bounded stable constraints and avoid development branch constraints such as `dev-main`.                                    |

For CI-specific mistakes, see `references/ci.md`.
