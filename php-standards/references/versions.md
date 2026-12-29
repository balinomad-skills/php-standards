# Versions

Features are tagged with their minimum version. This table is not exhaustive.

| Feature                                                                                                                                                                                                                                                  | Minimum version            |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------- |
| Enums, readonly properties, intersection types, `never`                                                                                                                                                                                                  | **8.1** (override only)    |
| Readonly classes, DNF types, `true`/`false`/`null` standalone types                                                                                                                                                                                      | **8.2** (override only)    |
| Typed class constants                                                                                                                                                                                                                                    | **8.3** (default baseline) |
| Property hooks, asymmetric visibility, `new` without parentheses                                                                                                                                                                                         | **8.4**                    |
| Pipe operator `\|>`, closures in constant expressions, `#[\NoDiscard]`, attributes on constants, `#[\Override]` on properties, static asymmetric visibility, promoted final properties, `clone()` with properties                                        | **8.5**                    |
| Default values for readonly properties, reference assignment on `WeakMap`, `__debugInfo()` on enums, `#[\Override]` on class constants, partial function application, mutating objects stored in constants, endianness modifiers for `pack()`/`unpack()` | **8.6**                    |

## Deprecated APIs

Do not use deprecated, soft-deprecated, removed, or no-op APIs for the declared PHP version in new or changed code. Flag existing usage and recommend the replacement. See `references/pitfalls.md` for the curated API table and `references/toolchain.md` for detection tools.
