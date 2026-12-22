# Minecraft Mod Package Structure Guidelines

This document defines package organization principles for NFactory
Minecraft mod projects.

## 1. Core Principles

- Organize packages around clear responsibilities.
- A package should represent a meaningful logical boundary, not merely a collection of similarly named classes.
- Prefer cohesive package structures over excessive fragmentation.
- Separate responsibilities when doing so improves readability, maintainability, or dependency management.
- Do not introduce package structures solely for hypothetical future requirements.

## 2. Responsibility Boundaries

- Packages SHOULD group classes according to their primary technical responsibilities.
- Classes with different responsibilities SHOULD be evaluated for separation.
- Responsibility separation does not necessarily require separate classes or packages.
- Classes MAY remain in the same package when separating them would reduce readability, maintainability, or clarity.
- Package boundaries SHOULD make dependencies and responsibility ownership easier to understand.

## 3. Package Granularity

- Packages SHOULD have a clear and cohesive responsibility.
- Avoid both excessively broad packages and unnecessary package fragmentation.
- Do not create separate packages solely to achieve a theoretical separation of responsibilities.
- Package separation SHOULD provide a meaningful improvement in readability, maintainability, dependency management, or architectural clarity.
- Do not create empty packages for anticipated future functionality.
- Package structures SHOULD reflect existing responsibilities rather than hypothetical future expansion.

## 4. Responsibility-Oriented Organization

Organize packages primarily around technical responsibilities.

Classes related to the same feature MAY be grouped together when doing so provides a clear and maintainable structure. However, feature cohesion alone does not justify placing unrelated responsibilities into the same package.

The following package structure is a recommended starting point:

- `block`
- `blockentity`
- `item`
- `menu`
- `entity`
- `recipe`
- `network`
- `config`
- `registry`
- `mixin`
- `client`

Client-side presentation packages, such as `screen` and `renderer`, MUST be placed under `client`.

Grouping classes by feature is optional and SHOULD NOT lead to unnecessary package fragmentation.

Use only packages that correspond to actual responsibilities in the project.

Projects MAY deviate from this structure when another organization provides clearer responsibility boundaries, dependency relationships, or maintainability.

Deviations SHOULD be based on concrete architectural reasons rather than personal preference, convenience alone, or anticipated future expansion.

Do not treat responsibility separation, class separation, and package separation as equivalent requirements.

## 5. Utility Classes

- Do not create a top-level `util` package as a general-purpose collection of unrelated utilities.
- Place utility classes near the functionality they support.
- Create a shared utility package only when its contents represent a genuinely shared responsibility.
- Avoid turning `util`, `common`, or `helper` packages into dumping grounds for miscellaneous code.
- Utility classes should have a clear purpose and scope.

## 6. Public API and Internal Implementation

- Separate public APIs from internal implementation when the project exposes functionality to other mods or external consumers.
- Keep implementation details inaccessible where practical.
- Use the narrowest appropriate visibility for classes, methods, and fields.
- Do not make classes or methods public without a concrete reason.
- Avoid exposing internal implementation structures as part of the public API.

## 7. Dependency Direction

- Package dependencies should follow clear and consistent directions.
- Avoid circular dependencies between packages.
- Shared functionality should not depend on the features that consume it.
- Avoid unnecessary cross-package access to internal implementation details.
- When dependency relationships become difficult to understand, reconsider the package boundaries.

## 8. Minecraft-Specific Considerations

- Mixin classes MUST be placed under the `mixin` package.
- Client-only classes other than Mixin classes MUST be placed under the `client` package.
- Client-only Mixin classes MAY be placed under the `mixin/client` package.
- Client/server class separation MUST follow the rules defined in [Mod Architecture](mod-architecture.md#7-client-and-server-separation).
- Mixin packages MAY be subdivided by target area or execution side when doing so improves clarity and maintainability.
- Avoid unnecessary package nesting solely for organizational consistency.

### Example Package Structure

```text
com.example.examplemod
├── ExampleMod.java
├── block
├── blockentity
├── client
│   ├── renderer
│   └── screen
├── config
├── entity
├── item
├── menu
├── mixin
│   ├── common
│   └── client
├── network
├── recipe
└── registry
```

## 9. Refactoring Existing Structures

- Inspect the existing package structure and dependencies before moving classes.
- Avoid moving classes solely to make the hierarchy look more uniform.
- Update imports, references, access modifiers, and related documentation when changing package boundaries.
- Check the impact of package changes on package-private access and other visibility-dependent code.
- When moving public classes, evaluate potential source and binary compatibility impacts for external consumers.
- Preserve functionality during structural refactoring.
- Prefer incremental changes over large-scale restructuring without a clear benefit.

A package structure is acceptable when it makes the project easier to understand and maintain, not merely when it follows a particular visual pattern.
