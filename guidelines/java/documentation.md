# Java Documentation Guidelines

This document defines documentation and commenting guidelines for NFactory Java projects.

## 1. Core Principles

- SHOULD explain intent, constraints, and behavior that cannot be easily understood from the code itself.
- SHOULD prefer self-explanatory code over comments that merely restate implementation details.
- MUST keep documentation accurate and consistent with the actual implementation.
- SHOULD avoid redundant, misleading, or outdated comments.
- SHOULD document non-obvious decisions and important design constraints.

## 2. Code Comments

- MUST follow the language conventions defined in Section 9.
- SHOULD write comments to explain why something is done, not merely what the code does.
- SHOULD add comments when the implementation has non-obvious behavior, limitations, or important assumptions.
- SHOULD avoid comments that repeat the meaning of clearly named variables or methods.
- SHOULD keep comments close to the code they describe.
- MUST update or remove comments whenever the related implementation changes.
- MUST NOT leave commented-out code in the project. Use version control to preserve previous implementations.

Example:

```java
// The target loot table ID may be unavailable during this callback.
if (isUnknownLootTable(lootTableId)) {
    return;
}
```

## 3. JavaDoc

SHOULD use JavaDoc for public APIs and elements whose behavior or usage requires explanation.

JavaDoc SHOULD describe:

- The purpose and responsibility of the element.
- Important behavior or side effects.
- Preconditions and postconditions.
- Parameter requirements and return-value semantics.
- Exceptions that callers may need to handle.

SHOULD use the appropriate tags:

- `@param` for parameters.
- `@return` for return values.
- `@throws` for exceptions.
- `@see` for related APIs.
- `@deprecated` when an API is deprecated.

SHOULD avoid JavaDoc that only repeats the method or class name.

## 4. Public APIs

- SHOULD document public APIs intended for use by other classes or projects.
- SHOULD clearly distinguish supported behavior from implementation details.
- SHOULD document compatibility expectations and important limitations.
- SHOULD avoid exposing internal implementation details as part of public documentation.
- MUST NOT promise behavior that the implementation does not guarantee.

## 5. Complex Logic and Algorithms

- SHOULD explain the reasoning behind non-obvious algorithms.
- SHOULD document important mathematical assumptions, data representations, and boundary conditions.
- SHOULD explain unusual bit operations, packing schemes, or low-level optimizations.
- SHOULD prefer a concise explanation of the algorithm over line-by-line comments.
- SHOULD include references to relevant specifications or external documentation when necessary.

## 6. Workarounds and Compatibility

When implementing a workaround for an external library, framework, or game-version issue, SHOULD:

- Explain the original problem.
- Explain why the workaround is necessary.
- Identify the affected library, framework, or version when known.
- Document any limitations or conditions under which the workaround is valid.
- Revisit the workaround when the affected dependency is updated.

## 7. TODO and FIXME

Use `TODO` for known work that has not yet been completed.

Use `FIXME` for known problems that require correction.

- MUST describe the remaining work or problem clearly.
- MUST include relevant context when the reason is not obvious.
- MUST NOT use vague notes such as `TODO: fix this`.
- SHOULD reference an issue when the work is tracked externally.
- SHOULD identify a responsible developer when ownership is known.
- MUST remove the marker when the work is completed.
- MUST NOT use TODO comments as a substitute for documenting current behavior.

Example:

```java
// TODO(#123): Replace this fallback after the registry migration.
```

## 8. Configuration and User-Facing Documentation

- SHOULD document configuration options, their defaults, and valid ranges.
- SHOULD explain the effects of changing configuration values.
- SHOULD document important dependencies and compatibility requirements.
- SHOULD keep user-facing documentation separate from internal implementation notes when their audiences differ.

## 9. Language Conventions

- MUST write all source code comments and JavaDoc in English.
- MUST NOT write source code comments or JavaDoc in Japanese or mix Japanese and English.
- SHOULD write technical documentation, including README files, in English.
- SHOULD write commit messages and pull request descriptions in English.
- MUST use the language appropriate to the intended audience for user-facing text, including localization resources.
- MUST NOT restrict localization resources to English when the project supports additional languages.
- SHOULD keep language conventions consistent within each documentation category.

## 10. Documentation Maintenance

- SHOULD update documentation when behavior or public interfaces change.
- MUST NOT retain obsolete documentation.
- MUST NOT document speculative features as if they already exist.
- SHOULD keep examples consistent with the current API.
- SHOULD prefer documenting stable behavior rather than temporary implementation details.
