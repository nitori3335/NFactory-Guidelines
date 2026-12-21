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
- SHOULD use IntelliJ IDEA's default formatting settings when no project-specific configuration exists.
- MAY deviate from NFactory formatting conventions when doing so improves consistency or readability.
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
- MAY retain deep nesting when it is imposed by Minecraft or Forge APIs, or when restructuring would reduce clarity.
- MUST NOT manually alter indentation solely to reduce visual indentation depth when doing so conflicts with the project's formatter configuration.

### Import Organization

- MUST follow the import organization settings defined by the project's IDE or formatter configuration.
- SHOULD use IntelliJ IDEA's default import organization settings when no project-specific configuration exists.
- MUST remove all unused imports.
- MUST NOT use wildcard imports unless the number of imports becomes excessive and wildcard imports provide a clear readability or maintainability benefit.
- MAY organize imports manually when necessary, but SHOULD preserve consistency with the project's existing conventions.

## 3. Methods

-
