# Java Documentation Guidelines

This document defines documentation and commenting guidelines for NFactory Java projects.

## 1. Core Principles

- Documentation should explain intent, constraints, and behavior that cannot be easily understood from the code itself.
- Prefer self-explanatory code over comments that merely restate implementation details.
- Keep documentation accurate and consistent with the actual implementation.
- Avoid redundant, misleading, or outdated comments.
- Document non-obvious decisions and important design constraints.

## 2. Code Comments

- **All source code comments must be written in English.**
- JavaDoc must also be written in English.
- Do not write comments in Japanese or mix Japanese and English.
- Write comments to explain why something is done, not merely what the code does.
- Add comments when the implementation has non-obvious behavior, limitations, or important assumptions.
- Avoid comments that repeat the meaning of clearly named variables or methods.
- Keep comments close to the code they describe.
- Update or remove comments whenever the related implementation changes.
- Do not leave commented-out code in the project. Use version control to preserve previous implementations.

Example:

```java
// The target loot table ID may be unavailable during this callback.
if (isUnknownLootTable(lootTableId)) {
    return;
}
```

Avoid:

```java
// ルートテーブルIDが不明か確認する
if (isUnknownLootTable(lootTableId)) {
    return;
}
```

## 3. JavaDoc

Use JavaDoc for public APIs and elements whose behavior or usage requires explanation.

JavaDoc should describe:

- The purpose and responsibility of the element.
- Important behavior or side effects.
- Preconditions and postconditions.
- Parameter requirements and return-value semantics.
- Exceptions that callers may need to handle.

Use the appropriate tags:

- `@param` for parameters.
- `@return` for return values.
- `@throws` for exceptions.
- `@see` for related APIs.
- `@deprecated` when an API is deprecated.

Avoid JavaDoc that only repeats the method or class name.

## 4. Public APIs

- Document public APIs intended for use by other classes or projects.
- Clearly distinguish supported behavior from implementation details.
- Document compatibility expectations and important limitations.
- Avoid exposing internal implementation details as part of public documentation.
- Do not promise behavior that the implementation does not guarantee.

## 5. Complex Logic and Algorithms

- Explain the reasoning behind non-obvious algorithms.
- Document important mathematical assumptions, data representations, and boundary conditions.
- Explain unusual bit operations, packing schemes, or low-level optimizations.
- Prefer a concise explanation of the algorithm over line-by-line comments.
- Include references to relevant specifications or external documentation when necessary.

## 6. Workarounds and Compatibility

When implementing a workaround for an external library, framework, or game-version issue:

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

- Document configuration options, their defaults, and valid ranges.
- Explain the effects of changing configuration values.
- Document important dependencies and compatibility requirements.
- Keep user-facing documentation separate from internal implementation notes
  when their audiences differ.

### Language Conventions

- MUST write source code comments and JavaDoc in English.
- SHOULD write technical documentation, including README files, in English.
- SHOULD write commit messages and pull request descriptions in English.
- User-facing text, including localization resources, MUST use the language
  appropriate to its intended audience.
- Localization resources MUST NOT be restricted to English when the project
  supports additional languages.
- Keep language conventions consistent within each documentation category.

## 9. Documentation Maintenance

- Update documentation when behavior or public interfaces change.
- Remove obsolete documentation.
- Do not document speculative features as if they already exist.
- Keep examples consistent with the current API.
- Prefer documenting stable behavior rather than temporary implementation details.
