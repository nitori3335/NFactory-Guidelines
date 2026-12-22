# Minecraft Mod Architecture Guidelines

This document defines architectural principles for Minecraft mods developed under NFactory.

## 1. Core Principles

- SHOULD keep the overall architecture simple, consistent, and maintainable.
- SHOULD separate responsibilities between components and systems.
- SHOULD prefer explicit dependencies and clear execution flows.
- SHOULD avoid unnecessary abstractions, indirection, and complexity.
- SHOULD follow established NFactory conventions across projects.
- SHOULD NOT introduce architectural patterns solely for hypothetical future requirements.
- SHOULD prefer solutions supported by Minecraft or the mod loader before implementing custom infrastructure.

## 2. Main Mod Class

- SHOULD keep the main mod class focused on initialization and high-level coordination.
- SHOULD NOT place feature implementations or unrelated business logic in the main mod class.
- SHOULD delegate registration and initialization tasks to their respective components.
- SHOULD avoid turning the main mod class into a general-purpose access point for unrelated functionality.
- SHOULD NOT use the main mod class as a container for arbitrary static fields and methods.
- Static constants required for mod identification or integration, such as `MOD_ID`, are acceptable.
- SHOULD avoid mutable global state and unrelated static utility methods.

## 3. Initialization and Lifecycle

- MUST use the lifecycle mechanisms provided by the mod loader.
- MUST perform initialization at the appropriate lifecycle stage.
- MUST NOT execute registration or initialization logic before the required environment is available.
- MUST make initialization order explicit when one component depends on another.
- SHOULD avoid unnecessary work during class loading or static initialization.
- SHOULD defer expensive initialization operations when they can be deferred safely.
- MUST ensure that initialization does not unintentionally execute multiple times.

## 4. Registration

- SHOULD keep registration responsibilities separate from feature implementation.
- MUST use the registration mechanisms provided by the mod loader and Minecraft.
- SHOULD follow consistent registration patterns across NFactory projects.
- SHOULD NOT scatter registration logic throughout unrelated classes.
- SHOULD NOT combine unrelated registration responsibilities into a single oversized class.
- MUST keep registry identifiers stable and meaningful.
- SHOULD NOT register objects dynamically when ordinary registration is sufficient.
- SHOULD NOT introduce unnecessary custom registration frameworks.

## 5. Component Responsibilities

- SHOULD give each class and component a clearly defined responsibility.
- SHOULD keep feature behavior separate from registration, configuration, and presentation logic.
- SHOULD NOT create classes that manage unrelated systems.
- SHOULD prefer direct and understandable interactions between components.
- SHOULD NOT introduce excessive delegation through multiple layers of trivial wrapper methods.
- SHOULD NOT introduce interfaces or abstract classes without a concrete architectural benefit.

## 6. Dependencies and Mod Compatibility

- MUST declare required dependencies explicitly.
- SHOULD avoid unnecessary external dependencies.
- SHOULD prefer Minecraft and mod-loader APIs when they provide sufficient functionality.
- SHOULD NOT depend on implementation details of other mods when a stable API is available.
- SHOULD keep optional integrations separate from required functionality.
- MUST check dependency versions and compatibility before relying on external APIs.
- MUST NOT assume that another mod is present unless it is declared as a required dependency or checked at runtime.

## 7. Client and Server Separation

- MUST keep client-only functionality separate from common and server-side logic.
- MUST NOT reference client-only classes from code that may be loaded on a dedicated server.
- MUST ensure that common initialization is safe in both client and dedicated server environments.
- SHOULD keep rendering, screens, key bindings, and other client-specific behavior in appropriate client-side components.
- MUST NOT assume that single-player execution makes client/server separation unnecessary.
- MUST consider the logical side on which an operation executes, not only the physical distribution environment.
- MUST ensure that code accessing client-only resources or APIs cannot be executed from server-side code paths.

## 8. Events and Hooks

- SHOULD use the mod loader's event system when it provides an appropriate extension point.
- MUST register event listeners in a predictable and consistent manner.
- SHOULD keep event handlers focused on the event they handle.
- MUST avoid registering duplicate listeners.
- SHOULD NOT use global event handlers as a substitute for proper component design.
- SHOULD prefer the narrowest appropriate event or hook for the intended behavior.

## 9. Configuration

- SHOULD use configuration systems provided by the mod loader when appropriate.
- SHOULD separate configuration definitions from the logic that consumes them.
- SHOULD provide sensible defaults.
- MUST validate configuration values where necessary.
- MUST handle invalid or out-of-range values safely.
- SHOULD NOT hardcode values that should reasonably be configurable.
- SHOULD NOT expose configuration options for implementation details that users do not need to control.

## 10. Data-Driven Design

- SHOULD prefer Minecraft's existing data-driven systems when they are suitable for the intended functionality.
- SHOULD use registries, tags, loot tables, recipes, and datapack resources where appropriate.
- SHOULD NOT hardcode data that should be supplied through existing data mechanisms.
- SHOULD NOT introduce custom data formats when existing Minecraft formats satisfy the requirements.
- SHOULD keep data definitions separate from processing logic when doing so improves maintainability.

## 11. Error Handling and Logging

Follow the rules defined in [Java Error Handling](../java/error-handling.md) and [Java Logging](../java/logging.md).

Handle failures at the layer responsible for responding to them. Preserve useful diagnostic information and avoid silently suppressing failures.

### Minecraft Runtime Considerations

- MUST follow the contracts and lifecycle requirements of Minecraft and the mod loader.
- MUST NOT suppress registry, resource-loading, networking, or lifecycle failures without an appropriate recovery strategy.
- MUST handle configuration and persistent data safely.
- External input validation MUST follow the rules defined in [Java Error Handling](../java/error-handling.md#4-validation-and-preconditions).
- SHOULD keep internal diagnostics separate from player-facing messages.
- SHOULD respect the distinction between logical client and logical server execution.
- SHOULD NOT introduce error handling that hides an incorrect lifecycle or side-loading design.

## 12. Networking and Thread Safety

- MUST treat all data received from network packets as untrusted input.
- MUST validate packet data on the receiving side before using it.
- MUST perform game-state modifications on the appropriate game thread.
- MUST NOT access or modify server-owned game state directly from a network thread.
- MUST schedule server-side operations through the appropriate server execution mechanism.
- MUST verify that the packet sender is authorized to perform the requested operation.
- MUST validate relevant conditions such as distance, dimension, permissions, target existence, and current game state when applicable.
- MUST revalidate mutable game-state conditions on the appropriate game thread immediately before applying the requested operation.
- MUST NOT rely on client-side validation as a security boundary.
- SHOULD keep packet handlers limited to decoding, validation, and scheduling the actual operation.
- SHOULD avoid sharing mutable data between threads without appropriate synchronization.

## 13. Performance Considerations

- SHOULD avoid unnecessary work in frequently executed code paths.
- SHOULD consider the execution frequency of tick handlers, event listeners, and rendering operations.
- SHOULD avoid repeated calculations or object allocations when they have a measurable performance impact.
- SHOULD prefer simple and efficient data structures appropriate to the workload.
- SHOULD NOT introduce caching or complex optimization mechanisms without a demonstrated need.
- SHOULD consider both client and dedicated server performance.

## 14. External Integrations

- SHOULD keep optional mod integrations separate from core functionality.
- MUST verify the availability and compatibility of optional dependencies before accessing their APIs.
- MUST isolate optional integration code to prevent unintended class loading when the optional dependency is absent.
- MUST ensure that the absence of an optional dependency does not prevent the base mod from loading.
- SHOULD avoid coupling core functionality to optional integrations.
- SHOULD keep compatibility workarounds documented and isolated where practical.

## 15. Architectural Changes

- SHOULD inspect existing dependencies and initialization flows before changing architecture.
- SHOULD avoid broad architectural changes when a localized solution is sufficient.
- SHOULD separate structural refactoring from functional changes whenever practical.
- MUST preserve existing behavior unless a behavior change is explicitly intended.
- SHOULD verify affected functionality after significant architectural changes.
- SHOULD document important architectural decisions and non-obvious constraints.

An architecture is acceptable when it makes the mod predictable, understandable, and maintainable without introducing unnecessary complexity.
