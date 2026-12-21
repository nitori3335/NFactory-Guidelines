# Java Naming Conventions

This document defines the naming conventions used across NFactory Java projects.

## 1. General Rules

- Use descriptive names that clearly communicate their purpose.
- Avoid unnecessary abbreviations.
- Use consistent terminology for the same concept throughout a project.
- Prefer clarity over brevity.

## 2. Naming Styles

| Element | Convention | Example |
|---|---|---|
| Package | `lowercase` | `loot.modifier` |
| Class | `UpperCamelCase` | `LootContextResolver` |
| Interface | `UpperCamelCase` | `HateContainer` |
| Enum | `UpperCamelCase` | `LootType` |
| Method | `lowerCamelCase` | `getLootLevel()` |
| Local variable | `lowerCamelCase` | `lootLevel` |
| Field | `lowerCamelCase` | `maxLevel` |
| Constant | `UPPER_SNAKE_CASE` | `MAX_LEVEL` |
| Enum constant | `UPPER_SNAKE_CASE` | `FISH_HATER` |
| Type parameter | Single uppercase letter for conventional generic roles; descriptive `UpperCamelCase` for domain-specific roles | `T`, `E`, `K`, `V`, `LootEntry` |

## 3. Acronyms and Abbreviations

Treat acronyms as ordinary words rather than writing them entirely in uppercase.

| Avoid | Preferred |
|---|---|
| `JSONData` | `JsonData` |
| `NBTTag` | `NbtTag` |
| `APIHandler` | `ApiHandler` |
| `URLPath` | `UrlPath` |

Names required by external APIs must preserve their original spelling. This includes overridden methods, implemented interface methods, and Mixin members that must match target members.

For example, an overridden Minecraft method named `getUUID()` must remain `getUUID()`, even though NFactory's naming convention would otherwise prefer `getUuid()`.

The same naming style applies to variables and methods:

- `jsonData`
- `nbtTag`
- `apiHandler`
- `urlPath`
- `uuid`

## 4. Method Naming

Use method prefixes according to their purpose.

| Prefix | Purpose | Example |
|---|---|---|
| `get` | Retrieve a value | `getLootLevel()` |
| `set` | Set a value | `setLootLevel()` |
| `is` | Check a boolean state | `isEnabled()` |
| `has` | Check ownership or existence | `hasEnchantment()` |
| `can` | Check whether an operation is possible | `canExtract()` |
| `create` | Create an instance or object | `createModifier()` |
| `calculate` | Perform a calculation | `calculateDamage()` |

Avoid using `process` as a generic method prefix when a more precise verb describes the operation. Use it only when processing itself is the clearest description of the method's responsibility.

Choose method names that describe the operation and its intent, rather than its implementation details.

## 5. Mixin Naming Exceptions

Mixin-injected methods and fields should use the mod ID as a prefix to reduce naming conflicts.

Example:

```java
crazyenchant$getHate()
crazyenchant$setHate(int hate)
```

This convention is an exception to the normal method and field naming rules.

## 6. Avoid Ambiguous Names

Avoid overly generic names when a more specific name is available.

Examples of names to reconsider:

- `data`
- `info`
- `manager`
- `helper`
- `temp`
- `value`

These names are not universally prohibited, but should be replaced when they fail to communicate the actual responsibility or meaning.

## 7. Refactoring Existing Code

When modifying existing code, do not perform purely mechanical renaming.

Check the meaning, responsibility, and usage of each identifier before changing it. Preserve established terminology where consistency is more important than stylistic preference.
