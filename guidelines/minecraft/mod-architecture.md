# Minecraft Mod Architecture Guidelines

This document defines architectural principles for Minecraft mods developed under NFactory.

## 1. Core Principles

- Keep the overall architecture simple, consistent, and maintainable.
- Separate responsibilities between components and systems.
- Prefer explicit dependencies and clear execution flows.
- Avoid unnecessary abstractions, indirection, and complexity.
- Follow established NFactory conventions across projects.
- Do not introduce architectural patterns solely for hypothetical future requirements.
- Prefer solutions supported by Minecraft or the mod loader before implementing custom infrastructure.

## 2. Main Mod Class

- Keep the main mod class focused on initialization and high-level coordination.
- Do not place feature implementations or unrelated business logic in the main mod class.
- Delegate registration and initialization tasks to their respective components.
- Avoid turning the main mod class into a general-purpose access point for unrelated functionality.
- Do not use the main mod class as a container for arbitrary static fields and methods.
- Static constants required for mod identification or integration, such as `MOD_ID`, are acceptable.
- Avoid mutable global state and unrelated static utility methods.

## 3. Initialization and Lifecycle

- Use the lifecycle mechanisms provided by the mod loader.
- Perform initialization at the appropriate lifecycle stage.
- Avoid executing registration or initialization logic before the required environment is available.
- Keep initialization order explicit when one component depends on another.
- Avoid unnecessary work during class loading or static initialization.
- Do not perform expensive operations during initialization when they can be deferred safely.
- Ensure that initialization does not unintentionally execute multiple times.

## 4. Registration

- Keep registration responsibilities separate from feature implementation.
- Use the registration mechanisms provided by the mod loader and Minecraft.
- Follow consistent registration patterns across NFactory projects.
- Avoid scattering registration logic throughout unrelated classes.
- Avoid combining unrelated registration responsibilities into a single oversized class.
- Keep registry identifiers stable and meaningful.
- Do not register objects dynamically when ordinary registration is sufficient.
- Avoid unnecessary custom registration frameworks.

## 5. Component Responsibilities

- Each class and component should have a clearly defined responsibility.
- Keep feature behavior separate from registration, configuration, and presentation logic.
- Avoid classes that manage unrelated systems.
- Prefer direct and understandable interactions between components.
- Avoid excessive delegation through multiple layers of trivial wrapper methods.
- Do not introduce interfaces or abstract classes without a concrete architectural benefit.

## 6. Dependencies and Mod Compatibility

- Declare required dependencies explicitly.
- Avoid unnecessary external dependencies.
- Prefer Minecraft and mod-loader APIs when they provide sufficient functionality.
- Avoid depending on implementation details of other mods when a stable API is available.
- Treat optional integrations separately from required functionality.
- Check dependency versions and compatibility before relying on external APIs.
- Do not assume that another mod is present unless it is declared as a required dependency or checked at runtime.

## 7. Client and Server Separation

- Keep client-only functionality separate from common and server-side logic.
- Do not reference client-only classes from code that may be loaded on a dedicated server.
- Ensure that common initialization is safe in both client and dedicated server environments.
- Keep rendering, screens, key bindings, and other client-specific behavior in appropriate client-side components.
- Do not assume that single-player execution makes client/server separation unnecessary.
- Consider the logical side on which an operation executes, not only the physical distribution environment.
- Ensure that code accessing client-only resources or APIs cannot be executed from server-side code paths.

## 8. Events and Hooks

- Use the mod loader's event system when it provides an appropriate extension point.
- Register event listeners in a predictable and consistent manner.
- Keep event handlers focused on the event they handle.
- Avoid registering duplicate listeners.
- Do not use global event handlers as a substitute for proper component design.
- Prefer the narrowest appropriate event or hook for the intended behavior.

## 9. Configuration

- Use configuration systems provided by the mod loader when appropriate.
- Separate configuration definitions from the logic that consumes them.
- Provide sensible defaults.
- Validate configuration values where necessary.
- Handle invalid or out-of-range values safely.
- Avoid hardcoding values that should reasonably be configurable.
- Do not expose configuration options for implementation details that users do not need to control.

## 10. Data-Driven Design

- Prefer Minecraft's existing data-driven systems when they are suitable for the intended functionality.
- Use registries, tags, loot tables, recipes, and datapack resources where appropriate.
- Avoid hardcoding data that should be supplied through existing data mechanisms.
- Do not introduce custom data formats when existing Minecraft formats satisfy the requirements.
- Keep data definitions separate from processing logic when doing so improves maintainability.

## 11. Error Handling and Logging

Follow the rules defined in [Java Error Handling](../java/error-handling.md) and [Java Logging](../java/logging.md).

Handle failures at the layer responsible for responding to them. Preserve useful diagnostic information and avoid silently suppressing failures.

### Minecraft Runtime Considerations

- Follow the contracts and lifecycle requirements of Minecraft and the mod loader.
- Do not suppress registry, resource-loading, networking, or lifecycle failures without an appropriate recovery strategy.
- Handle invalid configuration and persistent data safely.
- Validate data received from external sources, including configuration files, NBT, and network packets.
- Keep internal diagnostics separate from player-facing messages.
- Respect the distinction between logical client and logical server execution.
- Avoid introducing error handling that hides an incorrect lifecycle or side-loading design.

### Networking and Thread Safety

- MUST treat all data received from network packets as untrusted input.
- MUST validate packet data on the receiving side before using it.
- MUST perform game-state modifications on the appropriate game thread.
- MUST NOT access or modify server-owned game state directly from a network
  thread.
- MUST schedule server-side operations through the appropriate server
  execution mechanism.
- MUST verify that the packet sender is authorized to perform the requested
  operation.
- MUST validate relevant conditions such as distance, dimension, permissions,
  target existence, and current game state when applicable.
- MUST NOT rely on client-side validation as a security boundary.
- SHOULD keep packet handlers limited to decoding, validation, and scheduling
  the actual operation.
- SHOULD avoid sharing mutable data between threads without appropriate
  synchronization.

## 12. Performance Considerations

- Avoid unnecessary work in frequently executed code paths.
- Consider the execution frequency of tick handlers, event listeners, and rendering operations.
- Avoid repeated calculations or object allocations when they have a measurable performance impact.
- Prefer simple and efficient data structures appropriate to the workload.
- Do not introduce caching or complex optimization mechanisms without a demonstrated need.
- Consider both client and dedicated server performance.

## 13. External Integrations

- Keep optional mod integrations separate from core functionality.
- Check whether an optional dependency is available before accessing its classes or APIs.
- Ensure that the absence of an optional dependency does not prevent the base mod from loading.
- Avoid coupling core functionality to optional integrations.
- Keep compatibility workarounds documented and isolated where practical.

## 14. Architectural Changes

- Inspect existing dependencies and initialization flows before changing architecture.
- Avoid broad architectural changes when a localized solution is sufficient.
- Separate structural refactoring from functional changes whenever practical.
- Preserve existing behavior unless a behavior change is explicitly intended.
- Verify affected functionality after significant architectural changes.
- Document important architectural decisions and non-obvious constraints.

## 15. Design Review

When reviewing a mod architecture, consider:

- Are responsibilities clearly separated?
- Is the main mod class limited to initialization and coordination?
- Are registration and lifecycle operations handled consistently?
- Are dependencies explicit and necessary?
- Is client/server separation safe?
- Are existing Minecraft systems being used appropriately?
- Are optional integrations isolated?
- Are external inputs validated at appropriate boundaries?
- Is the architecture more complex than the requirements justify?

An architecture is acceptable when it makes the mod predictable, understandable, and maintainable without introducing unnecessary complexity.
