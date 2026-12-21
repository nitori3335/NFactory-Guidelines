# Java Coding Style

This document defines general coding style guidelines for NFactory Java projects.

## 1. Core Principles

- Prioritize readability over code brevity.
- Make the intent of code clear without requiring excessive context.
- Avoid unnecessary complexity and abstraction.
- Keep related logic together.
- Separate responsibilities when doing so improves clarity and maintainability.
- Follow the existing project architecture unless there is a clear reason to change it.

## 2. Formatting

- MUST use four spaces for indentation.
- MUST NOT use tab characters for indentation.
- MUST use braces for control structures, even when the body contains only one statement.
- MUST keep one statement per line.
- SHOULD keep lines within 120 characters.
- SHOULD separate logically distinct sections with blank lines.
- SHOULD avoid unnecessary blank lines and excessive vertical spacing.
- MUST follow the formatting configuration established by the project.
- MUST keep `.editorconfig` and formatter configuration consistent with this document.

The project may use Spotless or another formatter to enforce its formatting rules.
The choice of formatter is project-specific.

When formatting rules conflict, the project's committed formatter configuration
and `.editorconfig` take precedence over individual IDE defaults.

Example:

```java
if (isEnabled) {
    process();
}
```

Avoid:

```java
if (isEnabled) process();
```

### Import Organization

- MUST NOT use wildcard imports.
- SHOULD group imports into the following categories:
  1. Java standard library
  2. Third-party libraries
  3. Minecraft and mod-loader APIs
  4. Project-local classes
- SHOULD sort imports alphabetically within each group.
- MUST separate static imports from regular imports.
- MUST remove unused imports.

## 3. Methods

- Each method should have a clear and understandable responsibility.
- Avoid methods that perform several unrelated operations.
- Extract complex logic into separate methods when doing so improves readability.
- Do not split simple logic into excessive numbers of trivial methods.
- Keep method parameters limited to the information actually required.
- Avoid methods with excessive numbers of parameters. Consider a dedicated parameter object when the parameters represent a cohesive set of data.

Method extraction should clarify the code, not merely reduce line count.

## 4. Conditional Statements

- Prefer clear conditions over compact but difficult-to-read expressions.
- Use early returns when they reduce nesting and make the main execution path easier to follow.
- Avoid deeply nested conditional statements.
- Extract complicated conditions into well-named methods or boolean variables when appropriate.
- Do not introduce unnecessary boolean variables for simple conditions.

Example:

```java
if (!isValid(input)) {
    return;
}

process(input);
```

## 5. Loops and Iteration

- Choose iteration methods based on readability and behavior.
- Use enhanced `for` loops when they clearly express the intended operation.
- Use streams when they make data transformation or aggregation easier to understand.
- Avoid streams that contain deeply nested lambdas or complicated side effects.
- Do not use streams merely to replace ordinary loops.
- Avoid unnecessary intermediate collections and repeated traversal.

## 6. Variables and Scope

- Declare variables as close as reasonably possible to their first use.
- Keep variable scope as narrow as practical.
- Prefer immutable variables where possible.
- Use `final` when it meaningfully communicates that a value will not be reassigned.
- Avoid reusing variables for unrelated purposes.
- Avoid temporary variables that obscure rather than clarify the logic.

## 7. Object-Oriented Design

- Keep classes focused on a clear responsibility.
- Prefer composition over inheritance when inheritance does not represent a genuine "is-a" relationship.
- Avoid unnecessary inheritance hierarchies.
- Do not create interfaces solely for the possibility of future implementations.
- Introduce abstractions when they solve an actual design problem or provide a meaningful boundary.
- Avoid exposing internal implementation details unnecessarily.

## 8. Collections and Data Handling

- Choose collection types according to their intended behavior.
- Prefer interfaces such as `List`, `Set`, and `Map` for field and parameter declarations when the concrete implementation is not important.
- Avoid unnecessary copying of collections.
- Consider mutability and ownership when passing collections between classes.
- Do not expose mutable internal collections without a clear reason.

## 9. Exception Handling

Follow the rules defined in [Error Handling](error-handling.md).

This document focuses on general code structure and readability. Exception-handling policies are maintained in the dedicated guideline to avoid duplication.

## 10. Logging

Follow the rules defined in [Logging](logging.md).

Logging policies, including log levels, output destinations, and diagnostic information, are maintained in the dedicated guideline.

## 11. Refactoring

- Preserve existing behavior unless behavior changes are explicitly intended.
- Avoid combining unrelated refactoring with functional changes.
- Make changes in manageable steps.
- Remove obsolete code only after confirming that it is no longer needed.
- Do not introduce abstractions or dependencies without a concrete benefit.
- Verify affected functionality after significant changes.

## 12. Java Language Features

- MUST use only language features supported by the Java version configured
  for the target project.
- MUST NOT assume that a feature is available merely because it exists in
  a newer Java release.
- SHOULD use `record` for immutable data carriers when its semantics fit
  the intended design.
- MAY use `var` when the initializer makes the variable's type immediately
  clear.
- SHOULD use explicit types when `var` would make the code harder to understand.
- MUST NOT use `var` merely to shorten declarations.
