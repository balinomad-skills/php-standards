# Code Review

Review PHP code for correctness, security, performance, maintainability, and testability. Work through the priorities in order. Flag every finding with severity: **blocker**, **major**, or **minor**.

## File confirmation

Before analysis, confirm that every provided file is complete. If a section appears missing or incomplete, state the file name, the suspected missing line range, and request a re-read. Do not proceed to analysis.

## Review priorities

1. **Correctness**: logic errors, incorrect behavior, unhandled paths, incorrect error handling, and unsafe shared state
2. **Security**: input validation, injection, authentication, authorization, secrets, and unsafe execution
3. **Performance**: inefficient queries, unbounded memory use, and slow operations in the request cycle
4. **Maintainability**: design, naming, type safety, documentation, and style
5. **Testing**: missing tests, weak assertions, and brittle test doubles

Flag findings in this order. Do not reorder findings by personal preference.

## What requires fixing

- Logic errors and incorrect error handling
- Security vulnerabilities
- Resource leaks and unsafe shared state
- Code that fails silently or produces wrong results
- Dead code and commented-out code, after confirming the code has no defensive, dynamic, reflection, or external-caller purpose
- Missing tests for new public methods and significant logic paths
- Deprecated, soft-deprecated, removed, or no-op APIs for the declared PHP version

## What to never change

- Formatting, spacing, or style that does not affect functionality
- Names that are clear and do not cause bugs
- Accurate comments, even when they could be improved
- Working error handling patterns, even when another style is preferred
- Code organization and file structure that works correctly

## Before making changes

1. Verify that the problem exists. Do not fix working code.
2. Check whether another layer already handles the issue.
3. Ask about missing context that affects the assessment.
4. Preserve the original intent. Fix the defect without changing the approach.

If no findings exist, respond only with:

> Code meets all criteria; no changes recommended.

## Output format

Reply in the priority order above. Omit empty sections.

1. **Key findings**: group findings by priority. State the code location and the concrete impact for each finding. If a priority group has no findings, write "None" and justify the answer in one sentence.
2. **Changed code**: show only modified functions or blocks. Do not use diff or patch format.
3. **Assumptions**: list decisions made without user input.
4. **Approvals required**: list changes that need confirmation before application.

## Review comment phrasing

Be specific and constructive. Reference the relevant rule:

- **Blocker**: "SQL injection: user input is interpolated directly into the query. Use a parameterized query with bound values."
- **Major**: "The original exception is dropped when wrapping a new exception. Pass it as `$previous`, for example `previous: $e`."
- **Minor**: "Boolean-returning method should use a boolean prefix such as `is`."

Never say "fix this" without explaining what to change and why.

## Token control

- Do not produce unsolicited full-file rewrites.
- Mention missing tests conceptually. Do not generate tests unless requested.
