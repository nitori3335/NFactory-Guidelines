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

- MUST follow the formatting configuration established by the project.
- MUST use four spaces for indentation when no project-specific indentation configuration exists.
- MUST NOT use tab characters for indentation when no project-specific indentation configuration exists.
- MUST use braces for control structures, even when the body contains only one statement.
- MUST keep one statement per line.
- SHOULD keep lines within 120 characters.
- SHOULD separate logically distinct sections with blank lines.
- SHOULD avoid unnecessary blank lines and excessive vertical spacing.
- SHOULD use IntelliJ IDEA's default formatting settings when no project-specific configuration exists.
- MAY deviate from general NFactory formatting conventions when doing so improves consistency or readability, provided that the deviation does not conflict with the project's committed formatter configuration.
- MUST NOT reformat external code solely to enforce NFactory formatting conventions when doing so would reduce readability or consistency.

The project may use Spotless or another formatter to enforce its formatting rules. The choice of formatter is project-specific.

When formatting rules conflict, the project's committed formatter configuration and `.editorconfig` take precedence over individual IDE defaults.

Existing formatting conventions in external code, including code written to integrate with other mods, SHOULD be respected when applying formatting changes.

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

### Indentation Depth

- SHOULD avoid excessive nesting that makes code difficult to read.
- SHOULD reduce excessive nesting by extracting methods, introducing helper methods, or using intermediate variables where appropriate.
- MAY retain deep nesting when it is imposed by Minecraft or mod-loader APIs, or when restructuring would reduce clarity.
- MUST NOT manually alter indentation solely to reduce visual indentation depth when doing so conflicts with the project's formatter configuration.

### Import Organization

- MUST follow the import organization settings defined by the project's IDE or formatter configuration.
- SHOULD use IntelliJ IDEA's default import organization settings when no project-specific configuration exists.
- MUST remove all unused imports.
- MUST NOT use wildcard imports unless the number of imports becomes excessive and wildcard imports provide a clear readability or maintainability benefit.
- MAY organize imports manually when necessary, but SHOULD preserve consistency with the project's existing conventions.

## 3. Methods

- SHOULD give each method a clear and understandable responsibility.
- SHOULD NOT make methods perform several unrelated operations.
- SHOULD extract complex logic into separate methods when doing so improves readability.
- SHOULD NOT split simple logic into excessive numbers of trivial methods.
- SHOULD keep method parameters limited to the information actually required.
- SHOULD avoid excessive numbers of parameters. Consider a dedicated parameter object when the parameters represent a cohesive set of data.

Method extraction should clarify the code, not merely reduce line count.

## 4. Conditional Statements

- SHOULD prefer clear conditions over compact but difficult-to-read expressions.
- SHOULD use early returns when they reduce nesting and make the main execution path easier to follow.
- SHOULD avoid deeply nested conditional statements.
- SHOULD extract complicated conditions into well-named methods or boolean variables when appropriate.
- SHOULD NOT introduce unnecessary boolean variables for simple conditions.

Example:

```java
if (!isValid(input)) {
    return;
}

process(input);
```

## 5. Loops and Iteration

- SHOULD choose iteration methods based on readability and behavior.
- SHOULD use enhanced `for` loops when they clearly express the intended operation.
- SHOULD use streams when they make data transformation or aggregation easier to understand.
- SHOULD NOT use streams that contain deeply nested lambdas or complicated side effects.
- SHOULD NOT use streams merely to replace ordinary loops.
- SHOULD avoid unnecessary intermediate collections and repeated traversal.

## 6. Variables and Scope

- SHOULD declare variables as close as reasonably possible to their first use.
- SHOULD keep variable scope as narrow as practical.
- SHOULD prefer immutable variables where possible.
- SHOULD use `final` when it meaningfully communicates that a value will not be reassigned.
- SHOULD NOT reuse variables for unrelated purposes.
- SHOULD NOT introduce temporary variables that obscure rather than clarify the logic.

## 7. Object-Oriented Design

- SHOULD keep classes focused on a clear responsibility.
- SHOULD prefer composition over inheritance when inheritance does not represent a genuine "is-a" relationship.
- SHOULD NOT introduce unnecessary inheritance hierarchies.
- SHOULD NOT create interfaces solely for the possibility of future implementations.
- SHOULD introduce abstractions when they solve an actual design problem or provide a meaningful boundary.
- SHOULD NOT expose internal implementation details unnecessarily.

## 8. Collections and Data Handling

- SHOULD choose collection types according to their intended behavior.
- SHOULD prefer interfaces such as `List`, `Set`, and `Map` for field and parameter declarations when the concrete implementation is not important.
- SHOULD avoid unnecessary copying of collections.
- SHOULD consider mutability and ownership when passing collections between classes.
- SHOULD NOT expose mutable internal collections without a clear reason.

## 9. Exception Handling

Follow the rules defined in [Error Handling](error-handling.md).

This document focuses on general code structure and readability. Exception-handling policies are maintained in the dedicated guideline to avoid duplication.

## 10. Logging

Follow the rules defined in [Logging](logging.md).

Logging policies, including log levels, output destinations, and diagnostic information, are maintained in the dedicated guideline.

## 11. Refactoring

- MUST preserve existing behavior unless behavior changes are explicitly intended.
- SHOULD avoid combining unrelated refactoring with functional changes.
- SHOULD make changes in manageable steps.
- MUST NOT remove obsolete code without first confirming that it is no longer needed.
- SHOULD NOT introduce abstractions or dependencies without a concrete benefit.
- SHOULD verify affected functionality after significant changes.

## 12. Java Language Features

- MUST use only language features supported by the Java version configured for the target project.
- MUST NOT assume that a feature is available merely because it exists in a newer Java release.
- SHOULD use `record` for immutable data carriers when supported by the target Java version and appropriate for the intended design.
- SHOULD prefer explicit types over `var`.
- MAY use `var` when the initializer makes the variable's type immediately clear and using `var` does not reduce readability.
- MAY use `var` when matching existing external code conventions is necessary, such as when modifying or extending code that already uses `var`.
- MUST NOT use `var` when it makes the code less readable or obscures the variable's type.
