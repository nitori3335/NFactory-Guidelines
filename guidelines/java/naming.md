# Java Naming Conventions

This document defines the naming conventions used across NFactory Java projects.

## 1. General Rules

- MUST use descriptive names that clearly communicate their purpose.
- SHOULD NOT use unnecessary abbreviations.
- MUST use consistent terminology for the same concept throughout a project.
- SHOULD prioritize clarity over brevity.
- MUST NOT use abbreviations or shortened forms whose meaning cannot be understood from the project context.
- SHOULD ensure that names communicate their meaning without relying on surrounding comments for clarification.

## 2. Naming Styles

- MUST follow the naming conventions defined in the table below.

| Element | Convention | Example |
|---|---|---|
| Package | `lowercase` | `loot.modifier` |
| Class | `UpperCamelCase` | `LootContextResolver` |
| Record | `UpperCamelCase` | `LootContext` |
| Interface | `UpperCamelCase` | `HateContainer` |
| Enum | `UpperCamelCase` | `LootType` |
| Method | `lowerCamelCase` | `getLootLevel()` |
| Local variable | `lowerCamelCase` | `lootLevel` |
| Field | `lowerCamelCase` | `maxLevel` |
| Record component | `lowerCamelCase` | `registryKey` |
| Constant | `UPPER_SNAKE_CASE` | `MAX_LEVEL` |
| Enum constant | `UPPER_SNAKE_CASE` | `FISH_HATER` |
| Type parameter | Single uppercase letter for conventional generic roles; descriptive `UpperCamelCase` for domain-specific roles | `T`, `E`, `K`, `V`, `LootEntry` |

Use `UPPER_SNAKE_CASE` for constants, typically `static final` fields.

Fields that are only `final` but are not constants must use `lowerCamelCase`.

For example:

```java
private static final int MAX_LEVEL = 255;
private static final Logger LOGGER = ...;

private final ResourceLocation registryKey;
