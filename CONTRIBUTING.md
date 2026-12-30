# Contributing

This repository publishes one Agent Skill under `php-standards/`. A skill is valid with only `php-standards/SKILL.md`. A skill may also include `references/*.md` files that a model reads on demand. Repository files stay outside that folder. Contributions follow the same structural conventions the skill enforces on itself.

## Before opening a pull request

- Search existing issues first. Open an issue before a large change, so the scope can be agreed before the work is done.
- Keep each pull request to one concern. A content change and a repository tooling change belong in separate pull requests.
- **A wrong or outdated claim**: open an issue first if you are not certain of the fix, a pull request directly if you are. Cite a source (a release note, official documentation) for anything version-specific.
- **Missing coverage**: open an issue describing the gap before writing the content, so the scope can be agreed before the work is done.
- **Style or formatting only**: fine to submit directly.
- Do not assert a tool behavior or a rule effect without a citation, an executed check, or a direct artifact.
- Do not include credentials, tokens, personal paths, or private project data in issues, pull requests, tests, or commits.

## Structural rules this project holds itself to

- Each file under `references/` covers exactly one topic. If a change spans two topics, split it across two files.
- Every `references/*.md` file has a row in `SKILL.md`'s routing table. Adding a new reference file without a routing row is treated as incomplete.
- Rules are stated imperatively ("Always...", "Never...") with a concrete example, a good and bad pair where practical. A rule with no measurable condition is not a rule: "write clean code" fails this, "keep cyclomatic complexity under 15" passes.
- Every rule has exactly one owning file. Only the owning file states the rule as a requirement. If two files need the same rule, one owns it and the other cross-references it.
- A second file may restate an owned rule as an application, example, or failure case. This is allowed only when the second file approaches the topic from a different task angle, such as review, migration, or audit. The restatement must not add or change a requirement, and it must name the owning file. The restating file states its task angle in its opening paragraph and is routed only for that angle.
- `php-standards/SKILL.md`'s `name:` field matches the folder it lives in, exactly. A mismatch breaks skill discovery silently, with nothing to point at when it happens.
- `php-standards/SKILL.md` declares `license: MIT` at the top level, outside `metadata`. The generated repository ships an MIT license, and the manifest must agree with it.
- `SKILL.md`'s `description:` states the trigger condition in its first sentence, and includes at least one explicit exclusion ("Does not apply to...").
- `SKILL.md`'s `metadata.version` is unquoted. `metadata.updated`, when present, is quoted, for example `updated: "2026-12-18"`, because a YAML 1.1 parser parses an unquoted date as a date object.
- `SKILL.md`'s body stays under 500 lines. Anything longer belongs in `references/`, loaded on demand, not in the file every session pays for whether it is needed or not.

## Skill content rules

- Do not add citations, source notes, version-basis sections, verification sections, `unconfirmed` labels, or reviewer-facing material to `php-standards/`.
- Official PHP manual migration-guide lookup links in `references/versions.md` are the only exception to the no-citations rule. Limit them to official `php.net` migration hub and supported-versions pages for operational lookup. Do not add third-party mirrors or copied upstream content. Keep source-to-statement evidence in `audit/`.
- Do not remove a verified claim merely because it has no in-skill citation.
- Keep corrections and removals limited to the affected statements. Do not rewrite unaffected text.
- When a correction changes a rule or recommendation, update every file under `php-standards/references/` that repeats it.

## Markdown conventions

- Use one H1 per file.
- Fence code blocks and name the language.
- Use `-` for unordered lists.
- Do not use em dashes.
- Keep each paragraph on one source line. Do not wrap prose manually.
- Do not use horizontal rules between sections.
- Do not use bold text as a heading substitute.

CI runs ShellCheck, the structural check, the SkillMD lint, the link check, the release tools check, and the action pin check on every push to master and every pull request. The release tools check includes the Agent Skills validator, actionlint, and release artifact smoke tests. A final CI gate requires all jobs to succeed. You can run the structural check locally before you push.

| Check            | What it verifies                                                                                                                       | Failure meaning                                                                                                            |
| ---------------- | -------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| ShellCheck       | Shell syntax and common mistakes in `scripts/*.sh`.                                                                                    | A copied script may fail at runtime or behave unexpectedly.                                                                |
| Structural check | `SKILL.md` frontmatter, `license: MIT`, routing rows, cross-references when `references/` exists, no symbolic links, and no em dashes. | The skill structure, reference links, or repository text violates a structural rule.                                       |
| SkillMD lint     | `SKILL.md` against the SkillMD specification, with warnings treated as errors.                                                         | The skill would fail its published listing and audit.                                                                      |
| Link check       | Markdown links across the repository, with a temporary release-page exclusion until the first release exists.                          | A link points to a missing target.                                                                                         |
| Release tools    | Runs the Agent Skills validator, actionlint, and release artifact smoke tests.                                                         | A release would publish a broken or incomplete artifact, or the skill would not conform to the Agent Skills specification. |
| Action pins      | Third-party GitHub Actions use full release tags.                                                                                      | CI could run a floating or untrusted action version.                                                                       |

CI does not check content accuracy, duplication, SKILL.md body length, or naming. Those are a human review step.

The single-page `.txt` carries `SKILL.md` and `references/*.md` only. Any other file in the skill folder appears in the ZIP only.

## Workflow action pins

Third-party GitHub Actions are pinned to full release tags, for example `actions/checkout@v7.0.1`. Do not use floating major tags or commit SHAs. Dependabot updates the pins monthly. `scripts/check-action-pins.sh` enforces this rule in CI.

## Review

Pull requests are reviewed for trigger design, scope, inter-file overlap, routing, content quality, and the checks in `## Content audit checks` before merge. This can take a few days for anything beyond a small factual fix.

## Content audit checks

Run these checks for every content change. Each check states a condition to verify.

- Verify every PHP version gate in the stated coverage baseline and override guidance, including deprecated, soft-deprecated, removed, and no-op API replacements, not only the newest version.
- Verify PHPUnit examples use `#[Test]` and `#[DataProvider]` attributes with the required imports and no doc-comment metadata.
- Verify PHPStan and Larastan configuration blocks use current options, `level: max` for greenfield projects, and the package paths in `references/toolchain.md`.
- Verify framework examples and tooling match the active framework version policy for Laravel, Symfony, and CodeIgniter 4.
- Verify every PHP example is executable, or is marked illustrative, and passes the applicable PHP version checks.

## Documentation changes

Update `CHANGELOG.md` and `README.md` when a change affects users. State what changed and why. If no documentation change is needed, note that in the pull request.

## Versioning

This skill follows [Semantic Versioning](https://semver.org/). `metadata.version` in `php-standards/SKILL.md` holds the bare version, for example `1.0.0`, with no `v` prefix. Release tags add the prefix, for example `v1.0.0`.

- **MAJOR**: guidance that users depend on is removed or reversed, or the routing and always-on behavior changes in a way that invalidates results produced under the previous version.
- **MINOR**: new guidance, a new reference file, or new task coverage is added without invalidating existing behavior.
- **PATCH**: a correction that does not change what the skill tells a model to do, such as a typo, a broken link, or a factually wrong claim.

Record the version in `CHANGELOG.md` in the same pull request. After each audit, update `metadata.version` and, when present, `metadata.updated` in `php-standards/SKILL.md`. Confirm every metadata field the skill declares is accurate and current, and that `metadata.version` matches the version recorded in `CHANGELOG.md`. The release tag and the `metadata.version` value must describe the same release.

Before pushing a release tag, run the same check the release workflow runs:

```bash
bash scripts/check-version.sh --tag vX.Y.Z
```

The script validates `metadata.version`, the top `CHANGELOG.md` section, and the tag. The release workflow repeats the check against the tagged commit and refuses to publish when the values differ. Tags are protected, so validate before pushing.

`scripts/SCRIPT-VERSION` is a managed file. Do not edit it in this repository. It is independent of the skill release version. A script that is local to this repository does not change the value.

## Verifying a change before submitting

```bash
bash scripts/structural-check.sh
```

This runs the structural check described above. It checks `SKILL.md` frontmatter and, when `references/` exists, routing rows and cross-references. It rejects symbolic links inside the skill folder and em dashes in repository files. A single `SKILL.md` with no `references/` directory is valid. Fix whatever the check reports before opening the pull request. CI runs ShellCheck, the structural check, the SkillMD lint, the link check, the release tools check, and the action pin check on every push to master and every pull request.

## Releasing

Follow `## Versioning` for version, changelog, metadata, and release-tag validation, then complete the release sequence for the existing `balinomad-skills/php-standards` repository:

1. Update the top `CHANGELOG.md` section with the target version and actual release date.
2. Update `README.md` if the release changes user-facing coverage or installation behavior.
3. Run `bash scripts/check-version.sh`.
4. Run `actionlint -no-color` when workflow files changed.
5. Ensure the target commit is on `master` and the CI gate passes.
6. Verify `bash scripts/check-version.sh --tag vX.Y.Z`.
7. Create and push the annotated release tag `vX.Y.Z`.
8. Wait for the `Release` workflow CI and package jobs to succeed.
9. Verify `php-standards.zip` and `php-standards.txt` are attached to the release.
10. Add the release body manually. The release workflow only builds and attaches assets.
11. Download both release assets.
12. Unzip the ZIP into a temporary skills directory and verify the installed folder contains `SKILL.md` and all references.
13. Verify the single-page text reconstructs the expected file list with balanced boundaries.
14. Confirm no repository files are installed as part of the skill.
15. Compare the published assets with the tagged repository content.
16. Record the release verification in the audit file for the release audit, or in release notes when no audit applies.
