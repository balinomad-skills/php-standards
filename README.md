# php-standards

[![CI](https://github.com/balinomad-skills/php-standards/actions/workflows/ci.yml/badge.svg)](https://github.com/balinomad-skills/php-standards/actions/workflows/ci.yml) [![Latest release](https://img.shields.io/github/v/release/balinomad-skills/php-standards)](https://github.com/balinomad-skills/php-standards/releases) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) [![SkillMD](https://skillmd.com/badge/balinomad-skills/php-standards.svg)](https://skillmd.com/skills/balinomad-skills/php-standards)

Triggers on all PHP coding tasks: writing, reviewing, debugging, and improving PHP code, and on requests to plan migration from PHP versions below 8.1. Applies PHP coding standards and review rules to PHP source code, project layout, dependencies, testing, and tooling. Also triggers when .php files, composer.json, or composer.lock are present. Keywords: PHP, Laravel, Symfony, CodeIgniter, Composer, PSR, PHPUnit, artisan, strict_types, Packagist. Does not apply to general web-development questions that mention PHP incidentally. Does not apply to non-PHP code in a mixed-language project, where the matching language skill applies when available. Does not apply to generic CI/CD, security, or dependency questions that do not involve PHP or a PHP project.

## Install

### Claude Code

Download `php-standards.zip` from the [latest release](https://github.com/balinomad-skills/php-standards/releases/latest), then unzip it into your skills folder. The ZIP contains only the skill folder, with no repository files.

```bash
unzip php-standards.zip -d ~/.claude/skills
```

To remove the skill, delete `~/.claude/skills/php-standards`.

### skills.sh

```bash
npx skills add balinomad-skills/php-standards
```

Requires Node.js 22.20.0 or newer (the current `skills` package minimum). The command installs from the repository, not from the release ZIP. It installs into the current project by default. Add `-g` to install for all projects, `-a <agent>` to target specific agents, and `-y` to skip prompts. See the [skills.sh listing](https://skills.sh/skills/balinomad-skills/php-standards) for install counts and audit results, and the [skills CLI reference](https://skills.sh/docs/cli) for source formats and all options.

`npx skills update php-standards` updates the installed skill from its tracked source.

To remove the skill, run `npx skills remove php-standards`. Add `-g` for a global install, and `-a <agent>` to remove it from named agents only.

### SkillMD

```bash
npx get-skill add balinomad-skills/php-standards
```

Requires Node.js 18 or newer (the SkillMD CLI minimum). The command installs the full skill folder, including references. In a terminal, it asks for the scope and the agents to link. Use `-p` for the current project, `-g` for all projects, and `-a <agent>` to target specific agents. Add `-y` to skip prompts; with `-y`, the CLI selects project scope in a project directory and global scope otherwise. See the [SkillMD CLI reference](https://skillmd.com/docs/cli) for all options and install locations.

`npx get-skill update php-standards` re-fetches the skill from the source recorded in the SkillMD lock file.

To remove the skill, run `npx get-skill remove php-standards`. Add `-g` or `-p` to match the install scope. Add `-a <agent>` to unlink one agent and keep the canonical copy.

### claude.ai

Download `php-standards.zip` from the [latest release](https://github.com/balinomad-skills/php-standards/releases/latest). In claude.ai, open Customize > Skills, select the + button, choose + Create skill, then choose Upload a skill, and select the ZIP. Skills in claude.ai require code execution to be enabled.

To remove the skill, open Customize > Skills, open the skill, select the menu at the top of the page, then Delete. Confirm.

### Other agents that read the Agent Skills format

Copy the `php-standards/` folder from the release ZIP or from the repository to wherever that tool looks for skills. Do not install the repository files as the skill.

To remove the skill, delete the `php-standards/` folder from that tool's skills directory.

### No file upload or skill support

Download `php-standards.txt` from the [latest release](https://github.com/balinomad-skills/php-standards/releases/latest). It flattens this skill into one document for a chat-based LLM that has no file-upload or skill-execution support and can accept a document of this size.

Paste the block below as the message itself, with the full contents of the downloaded `php-standards.txt` immediately after it, in the same message. The quoted block is a wrapper issued by you, not a copy of the embedded block.

> Ingest the provided skill content. Parse the custom boundaries to reconstruct the directory structure. Treat `SKILL.md` and all enclosed files as your strict operational baseline for this entire session. Evaluate `SKILL.md` for any initialization protocol, preflight check, or starting instruction. If present, execute it immediately as your first response. If absent, acknowledge ingestion and wait for my next instruction.

Nothing is installed by this path, so there is nothing to remove.

## What's inside

php-standards governs PHP source code for writing, reviewing, debugging, and improving PHP projects. The default minimum version is PHP 8.3. For new projects, recommend PHP 8.5, with PHP 8.6 acceptable when dependencies support it; 8.3 remains the supported floor. Override-eligible with end-of-life warning: PHP 8.1 and 8.2. Reviewed against PHP 8.3 to 8.6 (2026-12).

- PHP and framework version detection at session start, including version policies and PHP/framework compatibility checks for Laravel 12/13, Symfony 6.4/7.4/8.1/8.2, and CodeIgniter 4
- Style and naming baseline for every coding task
- Reviewing and improving existing code, with common pitfalls
- Error handling, exceptions, and custom error types
- Security: SQL injection, XSS, CSRF, input validation, uploads, secrets, session security, mass assignment, symmetric encryption and key management, temporary files, and file and directory permissions
- Types: strict_types, union, intersection, and DNF types, and enums
- Project and package layout, PSR-4, and Composer
- Package and dependency selection: standard library and extensions first, Packagist package evaluation, license review, dependency hygiene, Composer plugin allowlists, and abandoned-package handling
- Configuration management: precedence, environment variables and .env, config files, fail-fast validation, secret redaction, and library versus application configuration
- Database access: PDO and DBAL selection, connection handling, transactions, NULL handling, migrations, and N+1 prevention
- HTTP clients: PSR-18 and PSR-7 usage, client reuse, timeouts, TLS verification, redirects, SSRF protection, and retries
- JSON and encoding: JSON encoding and decoding, error handling, depth limits, UTF-8, numbers, dates, streaming, and JSON boundaries
- Observability: PSR-3 structured logging, Monolog, log context and correlation IDs, metrics, tracing, and OpenTelemetry
- Performance: OPcache, caching, profiling, and background queues
- Testing: PHPUnit, Pest, mocking, data providers, coverage, and integration tests
- Tooling: PHP CS Fixer, PHPStan, Larastan, Rector, and GrumPHP
- CI/CD and pre-commit workflows: GitHub Actions, least-privilege permissions, PHP version matrices, Composer validation and audit, coverage, release artifacts, dependency updates, and pre-commit hooks
- Portability: runtime capability detection, operating-system differences, path and line-ending handling, fallbacks, and supported-platform testing
- CLI applications: argument parsing, exit codes, standard input/output/error, graceful shutdown, and testable command entrypoints
- PHPDoc tags, DocBlocks, generics, array shapes, and @template
- Always-on rules: strict_types, typed signatures, explicit property visibility, no @ error suppression, no eval, strict equality, no deprecated, soft-deprecated, removed, or no-op APIs, no closing tag in pure-PHP files, and project formatting conventions with PSR-12/PER as the default

## Example prompts

- Review the PHP files in app/Http/Controllers and the composer.json for a Laravel 13 project. Flag error-handling and security problems, then rewrite the failing methods with strict types and PHPDoc generics.
- We are starting a new Composer package on PHP 8.5. Propose a PSR-4 directory layout, add PHPStan and PHP CS Fixer configuration, and show how to type the result objects with union and DNF types.
- Our CodeIgniter 4.7 app has slow product listing pages and no tests for the pricing service. Profile the query and caching path, then write PHPUnit tests with data providers for the service.

## Documentation

- [Changelog](CHANGELOG.md)
- [Code of Conduct](CODE_OF_CONDUCT.md)
- [Contributing](CONTRIBUTING.md)
- [Security policy](SECURITY.md)
- [Releases](https://github.com/balinomad-skills/php-standards/releases)
- [Issues](https://github.com/balinomad-skills/php-standards/issues)

## License

Released under the MIT license, see [LICENSE](LICENSE).
