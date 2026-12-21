
# NFactory-Guidelines

Common development guidelines and design standards for NFactory projects.

These guidelines define shared conventions for code structure, implementation,
and maintenance across NFactory projects.

## Scope

These guidelines are not tied to a specific Minecraft version, Java version,
or mod loader.

Each project must explicitly define its supported environment through its
build configuration and project metadata, including:

- Minecraft version
- Java version
- Mod loader and its version
- Mapping set
- Nullability annotation system

Mojang official mappings are the default for code examples and API references
unless otherwise stated.

Project-specific requirements may extend these guidelines when necessary.
However, project-specific rules must not silently contradict shared NFactory
conventions.

## Normative Language

The following terms define the strength of each rule:

- **MUST / MUST NOT**: Absolute requirements or prohibitions.
- **SHOULD / SHOULD NOT**: Strong recommendations. Deviations require a
  reasonable justification.
- **MAY**: Optional practices that can be adopted when useful.

Rules without an explicit keyword should be interpreted according to their
wording and context. Absolute requirements should use MUST or MUST NOT.

## Guidelines

### Java

- [Naming Conventions](guidelines/java/naming.md)
- [Coding Style](guidelines/java/coding-style.md)
- [Documentation](guidelines/java/documentation.md)
- [Error Handling](guidelines/java/error-handling.md)
- [Logging](guidelines/java/logging.md)

### Minecraft

- [Mod Architecture](guidelines/minecraft/mod-architecture.md)
- [Mixin](guidelines/minecraft/mixin.md)
- [Package Structure](guidelines/minecraft/package-structure.md)

## Maintenance

- Shared guidelines should be updated when an established NFactory convention
  changes or a recurring design issue is identified.
- Changes must be reviewed for consistency with other guideline documents.
- Avoid duplicating rules across multiple documents. Each rule should have
  one canonical location, with other documents linking to it when necessary.
- Project-specific exceptions should be documented in the affected project.
- Examples must remain consistent with the rules and supported APIs they
  demonstrate.

## License

This project is licensed under the
Creative Commons Attribution 4.0 International License.

Copyright (c) 2026 NFactory
