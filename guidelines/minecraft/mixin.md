# Minecraft Mixin Guidelines

This document defines rules for using Mixin in NFactory Minecraft projects.

## 1. Core Principles

- Use Mixin only when the required behavior cannot be achieved appropriately through existing Minecraft, mod-loader, or mod APIs.
- Prefer public APIs, events, extension points, and registries over Mixin whenever they provide a suitable solution.
- Keep Mixin modifications as small and localized as possible.
- Avoid modifying behavior unrelated to the intended functionality.
- Prefer maintainable and compatibility-conscious implementations over shortcuts.
- Do not introduce Mixin solely for convenience.

## 2. Necessity and Scope

Before introducing a Mixin:

- Identify the exact behavior that needs to be modified.
- Check whether an existing API or event provides an appropriate extension point.
- Confirm that the target method or field is relevant to the intended behavior.
- Consider the effects on other mods and Minecraft systems.
- Avoid modifying entire methods when a smaller injection point is sufficient.

A Mixin should have one clearly defined purpose.

## 3. Injection Points

- Select the narrowest injection point that reliably achieves the intended behavior.
- Prefer injection points that are stable across supported versions.
- Avoid relying on implementation details that are likely to change.
- Use `HEAD`, `RETURN`, or other injection points according to the actual requirement.
- Avoid cancellable injections unless cancellation is necessary.
- Avoid modifying method arguments or return values without a clear reason.
- Do not use broad injections when a more precise target is available.

## 4. MixinExtras

- Prefer MixinExtras when it provides a safer, clearer, or more maintainable alternative to standard Mixin injection techniques.
- Use `@WrapOperation` instead of `@Redirect` when wrapping an existing operation is sufficient.
- Use `@Redirect` only when its behavior is specifically required or no suitable alternative exists.
- Prefer `@ModifyExpressionValue` over `@ModifyVariable` when only an expression's result needs to be modified.
- Use `@Local` to access local variables when supported and appropriate, rather than relying on fragile local capture techniques.
- Use `@WrapMethod` when wrapping an entire method is necessary and appropriate.
- Avoid using MixinExtras features when ordinary Mixin functionality provides a simpler and equally maintainable solution.
- Verify MixinExtras compatibility and availability before using its features.
- Do not introduce MixinExtras as a new dependency without considering whether it is already provided by the target environment or another declared dependency.

MixinExtras should be used to improve injection precision, compatibility, and readability, not merely to replace one annotation with another.

## 5. Target Selection

- Target only the classes and methods required for the functionality.
- Use explicit method descriptors when necessary to avoid ambiguous targets.
- Avoid targeting synthetic, compiler-generated, or otherwise unstable methods when possible.
- Verify target signatures against the actual Minecraft or dependency source for the supported version.
- Do not assume that a target's implementation remains unchanged between versions.

## 6. Mixin Class and Member Naming

- Follow the standard NFactory Java naming conventions.
- Name Mixin classes after their target classes, using the `<TargetClass>Mixin` suffix.
- When multiple Mixins target the same class, add a descriptive purpose to distinguish them.
- Prefix Mixin-injected methods and fields with the mod ID to reduce naming conflicts.
- Use `@Unique` for newly introduced fields and methods unless they intentionally implement or override a target interface member or another documented exception applies.
- Use descriptive names that identify each member's purpose.
- Avoid generic names that may collide with other injected members.

Example:

```java
@Mixin(LootPool.class)
public abstract class LootPoolMixin {
    @Unique
    private int crazyenchant$cachedLevel;

    @Unique
    private void crazyenchant$processLoot() {
        // Implementation
    }
}
```

## 7. Shadow Members

- Use `@Shadow` only when access to an existing target member is required.
- Match the target member's type and signature accurately.
- Avoid shadowing members that can be accessed through safer alternatives.
- Use `@Final` when the target field is final and the Mixin declaration requires it.
- Do not modify shadowed fields unless the intended behavior explicitly requires it.
- Preserve the exact names and signatures required to match target members.

## 8. Accessors and Invokers

- Prefer Accessors and Invokers when only access to an otherwise inaccessible member is required.
- Avoid injecting logic merely to expose a field or method.
- Keep access interfaces focused on the members they expose.
- Use descriptive method names and follow the standard naming conventions.
- Preserve names and signatures required by the target members or Mixin annotation contracts.

## 9. Overwrites

- `@Overwrite` is prohibited by default.
- An exception is permitted only when it is demonstrated that no other technically viable approach exists due to structural limitations.
- Convenience, implementation simplicity, or readability alone are never sufficient justification for using `@Overwrite`.
- Any exception must include a clear explanation of why alternative approaches are impossible.
- Preserve the original method contract unless a behavior change is explicitly intended.
- Consider compatibility with other Mixins and mods that may modify or overwrite the same method.
- Keep overwritten implementations as close to the original behavior as possible, except for the changes required by the feature.

## 10. Compatibility and Conflicts

- Consider that other mods may modify the same target.
- Avoid unnecessary assumptions about method execution order.
- Use injection requirements and expectations deliberately.
- Use `require` to enforce a minimum number of successful injections when the feature depends on those injections being applied.
- Use a permissive requirement only when the injection is intentionally optional and the feature can safely operate without it. Document that behavior.
- Use `expect` as a diagnostic expectation for injection counts, not as a replacement for runtime injection requirements.
- Keep the default Mixin priority unless a specific compatibility requirement justifies changing it.
- Document the reason whenever a non-default priority or permissive injection setting is necessary.
- Do not suppress Mixin failures merely to make startup appear successful.
- Test compatibility with relevant dependencies and supported configurations.
- Document known conflicts and version-specific workarounds.

## 11. Performance

- Avoid expensive operations inside frequently executed injected methods.
- Do not allocate unnecessary objects during tick, rendering, or other high-frequency operations.
- Avoid repeated registry lookups or expensive calculations when a safe alternative exists.
- Cache values only when necessary and when cache invalidation can be handled correctly.
- Ensure injected logic does not introduce unnecessary overhead when its functionality is inactive.

## 12. Client and Server Separation

Follow the client/server separation rules defined in [Mod Architecture](mod-architecture.md).

Mixin-specific requirements:

- Verify the side restrictions and loading behavior of each Mixin configuration.
- Ensure client-only Mixins are registered only in appropriate client environments.
- Test dedicated server startup when common Mixins are introduced.

## 13. Mixin Configuration

- Keep Mixin configurations organized and consistent.
- Use descriptive configuration names.
- Separate client and common configurations when appropriate.
- Declare required compatibility levels explicitly.
- Keep package declarations and configuration paths synchronized.
- Remove obsolete Mixin entries and unused classes.
- Do not enable debugging options in production configurations unless explicitly required.
- Keep refmap generation and configuration consistent with the project build setup.
- Ensure that every registered Mixin configuration corresponds to an existing configuration file.

## 14. Documentation

For non-trivial Mixins, document:

- Why the Mixin is necessary.
- Which behavior or limitation it addresses.
- Why the selected injection point is appropriate.
- Any known compatibility concerns.
- Any version-specific assumptions.

Keep explanations concise and written in English.

## 15. Testing and Maintenance

- Verify that the injection succeeds on every supported target version.
- Check startup logs for Mixin warnings and errors.
- Confirm that the intended behavior works in-game.
- Test relevant interactions with other mods when practical.
- Revisit Mixins when Minecraft, the mod loader, or target dependencies are updated.
- Remove Mixins when an appropriate public API becomes available.

## 16. Design Review

When reviewing a Mixin, consider:

- Is Mixin genuinely necessary?
- Is the injection point as narrow as practical?
- Is the target stable?
- Are naming conventions followed?
- Are newly introduced members appropriately marked with `@Unique`?
- Could the implementation conflict with other mods?
- Is an overwrite genuinely necessary?
- Are injection requirements and priorities justified?
- Does the injected logic introduce unnecessary overhead?
- Are client/server loading constraints respected?
- Is the reason for the Mixin documented?
- Is `@Overwrite` used? If so, is the absence of any technically viable alternative demonstrated?

A Mixin is acceptable when it provides necessary functionality with the smallest practical impact on the target system.
