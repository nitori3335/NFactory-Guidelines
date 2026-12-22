# Minecraft Mixin Guidelines

This document defines rules for using Mixin in NFactory Minecraft projects.

## 1. Core Principles

- SHOULD treat Mixin as a last resort and avoid using it when existing APIs provide an appropriate solution.
- SHOULD respect the existing behavior and design of Minecraft, the mod loader, and other mods.
- SHOULD keep Mixin modifications as small and localized as possible.
- MUST NOT modify behavior beyond what is necessary to achieve the intended functionality.
- SHOULD prefer maintainable and compatibility-conscious implementations over shortcuts.
- MUST NOT introduce Mixin solely for convenience.

## 2. Necessity and Scope

Before introducing a Mixin:

- MUST identify the exact behavior that needs to be modified.
- MUST check whether an existing API or event provides an appropriate extension point.
- MUST confirm that the target method or field is relevant to the intended behavior.
- SHOULD consider the effects on other mods and Minecraft systems.
- SHOULD avoid modifying entire methods when a smaller injection point is sufficient.

A Mixin SHOULD have one clearly defined purpose.

## 3. Injection Points

- SHOULD select the narrowest injection point that reliably achieves the intended behavior.
- SHOULD prefer injection points that are stable across supported versions.
- SHOULD NOT rely on implementation details that are likely to change.
- SHOULD use `HEAD`, `RETURN`, or other injection points according to the actual requirement.
- SHOULD NOT use cancellable injections unless cancellation is necessary.
- SHOULD NOT modify method arguments or return values without a clear reason.
- SHOULD NOT use broad injections when a more precise target is available.

## 4. MixinExtras

- SHOULD prefer MixinExtras when it provides a safer, clearer, or more maintainable alternative to standard Mixin injection techniques.
- SHOULD use `@WrapOperation` instead of `@Redirect` when wrapping an existing operation is sufficient.
- SHOULD use `@Redirect` only when its behavior is specifically required or no suitable alternative exists.
- SHOULD prefer `@ModifyExpressionValue` over `@ModifyVariable` when only an expression's result needs to be modified.
- SHOULD use `@Local` to access local variables when supported and appropriate, rather than relying on fragile local capture techniques.
- SHOULD use `@WrapMethod` when wrapping an entire method is necessary and appropriate.
- SHOULD NOT use MixinExtras features when ordinary Mixin functionality provides a simpler and equally maintainable solution.
- MUST verify MixinExtras compatibility and availability before using its features.
- MUST NOT introduce MixinExtras as a new dependency without considering whether it is already provided by the target environment or another declared dependency.

MixinExtras should be used to improve injection precision, compatibility, and readability, not merely to replace one annotation with another.

## 5. Target Selection

- MUST target only the classes and methods required for the functionality.
- SHOULD use explicit method descriptors when necessary to avoid ambiguous targets.
- SHOULD avoid targeting synthetic, compiler-generated, or otherwise unstable methods when possible.
- MUST verify target signatures against the actual Minecraft or dependency source for the supported version.
- MUST NOT assume that a target's implementation remains unchanged between versions.

## 6. Mixin Class and Member Naming

- MUST follow the standard NFactory Java naming conventions.
- MUST name Mixin classes using the target class name and the `Mixin` suffix.
- MAY insert a descriptive purpose between the target class name and the `Mixin` suffix when necessary to distinguish multiple Mixins targeting the same class.
- Mixin-injected methods and fields MUST follow the mod ID prefix convention defined in [Java Naming](../java/naming.md).
- MUST use `@Unique` for newly introduced members that are merged into the target class, unless their names or behavior are governed by a specific Mixin annotation contract or another documented exception applies.
- SHOULD use descriptive names that identify each member's purpose.
- SHOULD avoid generic names that may collide with other injected members.

Examples:

```java
@Mixin(LootPool.class)
public abstract class LootPoolMixin {
    @Unique
    private int crazyenchant$cachedLevel;

    @Unique
    private void crazyenchant$updateCachedLevel() {
        // Implementation
    }
}
```

When multiple Mixins target the same class:

```java
LootPoolMixin
LootPoolValidationMixin
LootPoolCompatibilityMixin
```

## 7. Shadow Members

- SHOULD use `@Shadow` only when access to an existing target member is required.
- MUST match the target member's type and signature accurately.
- SHOULD avoid shadowing members that can be accessed through safer alternatives.
- MUST use `@Final` when the target field is final and the Mixin declaration requires it.
- MUST NOT modify shadowed fields unless the intended behavior explicitly requires it.
- MUST preserve the exact names and signatures required to match target members.

## 8. Accessors and Invokers

- SHOULD prefer Accessors and Invokers when only access to an otherwise inaccessible member is required.
- SHOULD NOT inject logic merely to expose a field or method.
- SHOULD keep access interfaces focused on the members they expose.
- SHOULD use descriptive method names and follow the standard naming conventions.
- MUST preserve names and signatures required by the target members or Mixin annotation contracts.

## 9. Overwrites

- MUST NOT use `@Overwrite` unless no other technically viable approach exists due to structural limitations.
- Convenience, implementation simplicity, or readability alone are never sufficient justification for using `@Overwrite`.
- Any exception must include a clear explanation of why alternative approaches are impossible.
- MUST preserve the original method contract unless a behavior change is explicitly intended.
- SHOULD consider compatibility with other Mixins and mods that may modify or overwrite the same method.
- SHOULD keep overwritten implementations as close to the original behavior as possible, except for the changes required by the feature.

## 10. Compatibility and Conflicts

- SHOULD consider that other mods may modify the same target.
- SHOULD NOT make unnecessary assumptions about method execution order.
- SHOULD use injection requirements and expectations deliberately.
- MUST enforce an appropriate minimum injection count for required injections, either through an explicit `require` value or the project's configured default requirement.
- MAY use a permissive requirement only when the injection is intentionally optional and the feature can safely operate without it. Such behavior MUST be documented.
- SHOULD use `expect` as a diagnostic expectation for injection counts, not as a replacement for runtime injection requirements.
- SHOULD keep the default Mixin priority unless a specific compatibility requirement justifies changing it.
- MUST document the reason whenever a non-default priority or permissive injection setting is necessary.
- MUST NOT suppress Mixin failures merely to make startup appear successful.
- SHOULD test compatibility with relevant dependencies and supported configurations.
- SHOULD document known conflicts and version-specific workarounds.

## 11. Performance

- SHOULD avoid expensive operations inside frequently executed injected methods.
- SHOULD NOT allocate unnecessary objects during tick, rendering, or other high-frequency operations.
- SHOULD avoid repeated registry lookups or expensive calculations when a safe alternative exists.
- SHOULD cache values only when necessary and when cache invalidation can be handled correctly.
- SHOULD ensure injected logic does not introduce unnecessary overhead when its functionality is inactive.

## 12. Client and Server Separation

Follow the client/server separation rules defined in [Mod Architecture](mod-architecture.md).

Mixin-specific requirements:

- MUST verify the side restrictions and loading behavior of each Mixin configuration.
- MUST ensure client-only Mixins are registered only in appropriate client environments.
- SHOULD test dedicated server startup when common Mixins are introduced.

## 13. Mixin Configuration

- SHOULD keep Mixin configurations organized and consistent.
- SHOULD use descriptive configuration names.
- SHOULD separate client and common configurations when appropriate.
- MUST declare required compatibility levels explicitly.
- MUST keep package declarations and configuration paths synchronized.
- MUST remove obsolete Mixin entries and unused classes.
- MUST NOT enable debugging options in production configurations unless explicitly required.
- MUST keep refmap generation and configuration consistent with the project build setup.
- MUST ensure that every registered Mixin configuration corresponds to an existing configuration file.

## 14. Documentation

For non-trivial Mixins, the following information MUST be documented:

- Why the Mixin is necessary.
- Which behavior or limitation it addresses.
- Why the selected injection point is appropriate.
- Any known compatibility concerns.
- Any version-specific assumptions.

Documentation SHOULD be concise and written in English.

## 15. Testing and Maintenance

- MUST verify that the injection succeeds on every supported target version.
- MUST check startup logs for Mixin warnings and errors.
- MUST confirm that the intended behavior works in-game.
- SHOULD test relevant interactions with other mods when practical.
- SHOULD revisit Mixins when Minecraft, the mod loader, or target dependencies are updated.
- SHOULD remove Mixins when an appropriate public API becomes available.

A Mixin is acceptable when it provides necessary functionality with the smallest practical impact on the target system.
