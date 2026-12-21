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

- Each package should have a clearly identifiable responsibility.
- Keep classes in their respective responsibility-based packages, even when they belong to the same feature.
- Do not group classes by feature merely because they work closely together.
- Separate unrelated functionality even when the implementation is small.
- Do not confuse responsibility separation with mandatory class separation.
- A single class may be sufficient to represent a package's responsibility. However, do not create additional package layers without a clear reason.

## 3. Package Granularity

- Avoid creating a package for every class.
- Avoid excessively deep package hierarchies.
- Do not create empty packages for functionality that may be implemented in the future.
- Introduce subpackages when a responsibility becomes sufficiently large or contains distinct functional areas.
- Prefer a small number of meaningful packages over many narrowly defined packages.

## 4. Responsibility-Oriented Organization

- Organize classes primarily by their technical responsibility, not by the Minecraft object or feature they belong to.
- Use consistent responsibility-based packages across NFactory projects.
- Classes belonging to the same block, item, or feature should not be grouped into a dedicated package solely because they are related.
- Place classes in their respective responsibility packages.
- Use the following package names consistently when the corresponding
  responsibilities exist:

  | Package | Responsibility |
  |---|---|
  | `block` | Block implementations |
  | `blockentity` | Block entity implementations |
  | `item` | Item implementations |
  | `menu` | Menu and container logic |
  | `screen` | Client-side screen implementations |
  | `entity` | Entity implementations |
  | `recipe` | Recipe implementations |
  | `network` | Network packet definitions and handling |
  | `config` | Configuration definitions and handling |
  | `registry` | Registration code, when centralized registration is used |
  | `mixin` | Mixin implementations |
  | `client` | Other client-only functionality |

- Do not create packages for responsibilities that do not exist in the project.
- Do not create additional package layers solely to follow this list.
- Avoid feature-specific package hierarchies that cause structural differences between projects.
- Deviations from the standard package structure are exceptional and require a demonstrable technical necessity.
- Convenience, feature cohesion, or anticipated future expansion alone are not sufficient reasons for deviation.

This convention is intended to reduce structural inconsistencies between NFactory projects and make code easier to navigate across different mods.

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

- Organize blocks, items, enchantments, loot functionality, networking, and other systems according to their actual responsibilities.
- Use consistent responsibility-based packages for Minecraft registration types across NFactory projects.
- Do not introduce project-specific package structures merely because a mod has more registration types or features.
- Keep registration code organized without allowing registration structure to dictate the entire package hierarchy.
- MUST place Mixin classes under the `mixin` package.
- MUST keep Mixin implementation details separate from ordinary feature logic.
- MUST place client-only functionality under the `client` package.
- MUST NOT place client-only classes in common packages.
- SHOULD separate client and common Mixins into subpackages when they use
  different Mixin configurations.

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
- Preserve functionality during structural refactoring.
- Prefer incremental changes over large-scale restructuring without a clear benefit.

## 10. Design Review

When evaluating a package structure, consider:

- Does each package have a clear responsibility?
- Are closely related classes unnecessarily separated?
- Are unrelated responsibilities grouped together?
- Is the hierarchy deeper than necessary?
- Are dependencies between packages understandable?
- Does the structure reflect actual functionality rather than speculative future expansion?

A package structure is acceptable when it makes the project easier to understand and maintain, not merely when it follows a particular visual pattern.
