# Minecraft Mixin Guidelines

This document defines rules for using Mixin in NFactory Minecraft projects.

## 1. Core Principles

- Use Mixin only when the required behavior cannot be achieved appropriately through existing Minecraft, Forge, or mod APIs.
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

## 6. Method and Field Naming

- Follow the standard NFactory Java naming conventions.
- Prefix Mixin-injected methods and fields with the mod ID to reduce naming conflicts.
- Use descriptive names that identify their purpose.
- Avoid generic names that may collide with other injected members.

Example:

```java
@Unique
private int crazyenchant$cachedLevel;

@Unique
private void crazyenchant$processLoot() {
    // Implementation
}
```

## 7. Shadow Members

- Use `@Shadow` only when access to an existing target member is required.
- Match the target member's type and signature accurately.
- Avoid shadowing members that can be accessed through safer alternatives.
- Use `@Final` when the target field is final and the Mixin declaration requires it.
- Do not modify shadowed fields unless the intended behavior explicitly requires it.

## 8. Accessors and Invokers

- Prefer Accessors and Invokers when only access to an otherwise inaccessible member is required.
- Avoid injecting logic merely to expose a field or method.
- Keep access interfaces focused on the members they expose.
- Use descriptive method names and follow the standard naming conventions.

## 9. Compatibility and Conflicts

- Consider that other mods may modify the same target.
- Avoid unnecessary assumptions about method execution order.
- Use injection requirements and expectations deliberately.
- Do not suppress Mixin failures merely to make startup appear successful.
- Do not use excessively permissive injection settings without a documented reason.
- Test compatibility with relevant dependencies and supported configurations.
- Document known conflicts and version-specific workarounds.

## 10. Performance

- Avoid expensive operations inside frequently executed injected methods.
- Do not allocate unnecessary objects during tick, rendering, or other high-frequency operations.
- Avoid repeated registry lookups or expensive calculations when a safe alternative exists.
- Cache values only when necessary and when cache invalidation can be handled correctly.
- Ensure injected logic does not introduce unnecessary overhead when its functionality is inactive.

## 11. Client and Server Separation

- Keep client-only Mixins separate from common and server-side Mixins.
- Do not reference client-only classes from Mixins that may be loaded on a dedicated server.
- Verify the side restrictions and loading behavior of each Mixin configuration.
- Test dedicated server startup when common Mixins are introduced.

## 12. Mixin Configuration

- Keep Mixin configurations organized and consistent.
- Use descriptive configuration names.
- Separate client and common configurations when appropriate.
- Declare required compatibility levels explicitly.
- Keep package declarations and configuration paths synchronized.
- Remove obsolete Mixin entries and unused classes.
- Do not enable debugging options in production configurations unless explicitly required.
- Keep refmap generation and configuration consistent with the project build setup.
- Ensure that every registered Mixin configuration corresponds to an existing configuration file.

## 13. Documentation

For non-trivial Mixins, document:

- Why the Mixin is necessary.
- Which behavior or limitation it addresses.
- Why the selected injection point is appropriate.
- Any known compatibility concerns.
- Any version-specific assumptions.

Keep explanations concise and written in English.

## 14. Testing and Maintenance

- Verify that the injection succeeds on every supported target version.
- Check startup logs for Mixin warnings and errors.
- Confirm that the intended behavior works in-game.
- Test relevant interactions with other mods when practical.
- Revisit Mixins when Minecraft, Forge, or target dependencies are updated.
- Remove Mixins when an appropriate public API becomes available.

## 15. Design Review

When reviewing a Mixin, consider:

- Is Mixin genuinely necessary?
- Is the injection point as narrow as practical?
- Is the target stable?
- Are naming conventions followed?
- Could the implementation conflict with other mods?
- Does the injected logic introduce unnecessary overhead?
- Are client/server loading constraints respected?
- Is the reason for the Mixin documented?

A Mixin is acceptable when it provides necessary functionality with the smallest practical impact on the target system.
