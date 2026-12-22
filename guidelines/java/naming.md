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

Use `UPPER_SNAKE_CASE` for constants, typically `static final` fields representing fixed values.

Static final fields that hold service instances or other non-constant objects, such as loggers, are not automatically considered constants and SHOULD use `lowerCamelCase`.

For static final logger instances, MAY use `LOGGER` to follow established Minecraft modding conventions.

Fields that are only `final` but are not constants must use `lowerCamelCase`.

For example:

```java
private static final int MAX_LEVEL = 255;

private static final Logger logger = ...;

private static final Logger LOGGER = ...;

private final ResourceLocation registryKey;
```

## 3. Acronyms and Abbreviations

- MUST retain the uppercase spelling of acronyms conventionally written in uppercase.
- MUST use established acronym spellings consistently throughout the project.
- SHOULD prioritize clear word boundaries and readability when multiple acronyms or words are combined.
- MUST preserve the original spelling of names required by external APIs, including overridden methods, implemented interface methods, and Mixin members that must match target members.

Examples:

| Element | `UpperCamelCase` | `lowerCamelCase` |
|---|---|---|
| NBT | `NBTTag` | `nbtTag` |
| JSON | `JSONData` | `jsonData` |
| API | `APIHandler` | `apiHandler` |
| URL | `URLPath` | `urlPath` |
| UUID | `UUIDResolver` | `uuidResolver` |

## 4. Method Naming

| Prefix | Purpose | Example |
|---|---|---|
| `get` | Retrieve a value | `getLootLevel()` |
| `set` | Set a value | `setLootLevel()` |
| `is` | Check a boolean state | `isEnabled()` |
| `has` | Check ownership or existence | `hasEnchantment()` |
| `can` | Check whether an operation is possible | `canExtract()` |
| `create` | Create an instance or object | `createModifier()` |
| `calculate` | Perform a calculation | `calculateDamage()` |

- SHOULD use method prefixes according to their purpose.
- SHOULD use prefixes such as `is`, `has`, or `can` for boolean-returning methods whenever appropriate.
- SHOULD NOT use names such as `get` for methods that perform side effects.
- SHOULD use method names that describe the operation and, whenever possible, its intent.
- SHOULD NOT use `process` as a generic method prefix when a more precise verb describes the operation. Use it only when processing itself is the clearest description of the method's responsibility.

## 5. Mixin Naming Exceptions

- MUST prefix newly introduced fields and methods that are merged into the target class with the lowercase mod ID, unless their names or behavior are governed by a specific Mixin annotation contract or another documented exception.
- MUST keep the mod ID prefix lowercase.
- MUST preserve the target's original spelling for members that must match target members, such as `@Shadow` members.
- MUST NOT apply the mod ID prefix requirement to Mixin-only members that are not merged into the target class.
- MAY use the mod ID prefix for Mixin injection handler methods, such as methods annotated with `@Inject`, `@Redirect`, or `@ModifyVariable`. The prefix is not required for these methods.

Example:

```java
crazyenchant$calculateHate()
crazyenchant$setHate(int hate)
crazyenchant$storedHate
```

This convention is an exception to the normal method and field naming rules.

Names that must match target members, such as `@Shadow` members and other Mixin members subject to target-name requirements, must preserve the target's original spelling.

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

Additional guidelines:

- Short names are acceptable when their meaning is clear from context.
- Established project abbreviations may be used consistently.
- Prefer temporary variable names that communicate the value's purpose or the operation being performed.
- Include units, targets, or other relevant context in names when necessary to avoid ambiguity.

For example:

```java
int time;          // Unit is unclear
int timeoutTicks;  // Unit is explicit

int value;         // Meaning is unclear
int maxLevel;      // Purpose is explicit
```

## 7. Refactoring Existing Code

When modifying existing code, do not perform purely mechanical renaming by default.

Check the meaning, responsibility, and usage of each identifier before changing it.

- Preserve established terminology where consistency is more important than stylistic preference.
- Check references and external dependencies before renaming identifiers.
- Do not treat persistent or externally referenced identifiers, such as Registry IDs, ResourceLocations, NBT keys, Config keys, and Network IDs, as ordinary Java identifiers.
- When renaming such identifiers could break compatibility with existing data or external integrations, evaluate the impact and consider migration procedures where necessary.

### Initial Naming Standardization Exception

During the initial standardization of existing NFactory projects to comply with these naming conventions, large-scale and mechanical renaming is permitted.

This exception applies only to the initial standardization effort.

Even during this process, compatibility-sensitive identifiers such as Registry IDs, ResourceLocations, NBT keys, Config keys, and Network IDs must be evaluated separately to avoid unintended compatibility breaks.

After the initial standardization is complete, the normal refactoring rules apply.
