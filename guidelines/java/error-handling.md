# Java Error Handling Guidelines

This document defines error handling rules for Java code in NFactory projects.

## 1. Core Principles

- MUST handle failures explicitly and predictably.
- MUST NOT silently ignore or swallow failures.
- MUST preserve the original cause of an error when propagating or wrapping exceptions.
- SHOULD handle errors at the layer that has enough context to make an appropriate decision.
- SHOULD NOT use exceptions as a substitute for ordinary control flow.
- SHOULD avoid introducing unnecessary complexity into normal execution paths.

## 2. Exception Handling

- Catch exceptions only when there is a meaningful action to take.
- Avoid catching exceptions merely to prevent a method from terminating.
- MUST NOT silently ignore caught exceptions.
- SHOULD catch the most specific exception type that can be handled appropriately.
- SHOULD NOT use overly broad exception catches such as `catch (Exception)` in ordinary application logic.
- MUST NOT catch `Throwable` in ordinary application logic.
- MAY catch `Exception` at a deliberate boundary when handling a broad range of exceptions is necessary.
- MAY catch `Throwable` only at a top-level failure boundary when required for crash reporting, failure recording, or cleanup. In such cases, it MUST be rethrown unless the runtime or framework contract explicitly requires otherwise.
- MAY use `try-catch` when required by technical constraints of Minecraft, a mod loader, Mixin, or other APIs, even when ordinary exception handling would not otherwise require it. Such usage MUST have a clear technical justification and MUST NOT silently discard failures.
- Do not catch errors that the current layer cannot meaningfully recover from.
- Keep `try` blocks as small as practical.

## 3. Exception Propagation

- Allow exceptions to propagate when the current layer cannot handle them appropriately.
- Do not catch and rethrow an exception without adding meaningful context or performing necessary cleanup.
- When wrapping an exception, preserve the original cause.
- Avoid replacing a meaningful exception with a generic exception that loses diagnostic information.
- Use exception types that accurately represent the failure.
- When exceptions cannot be propagated due to framework or API constraints, handle them according to the relevant contract while preserving enough information to diagnose the original failure.
- When adding context to an exception, include information that helps the caller identify the failed operation or affected object.

Example:

```java
try {
    loadData();
} catch (IOException exception) {
    throw new IllegalStateException("Failed to load required data.", exception);
}
```

## 4. Validation and Preconditions

- Validate external input at appropriate boundaries.
- Do not repeat the same validation unnecessarily across trusted internal calls.
- Reject invalid arguments with appropriate exceptions when a method's contract requires valid input.
- Use `IllegalArgumentException` for invalid arguments.
- Use `IllegalStateException` when an object or system is in an invalid state for the requested operation.
- Avoid returning misleading default values when an operation has actually failed.
- Keep validation logic close to the boundary where untrusted or externally supplied data enters the system.
- Treat data from configuration files, NBT, network packets, command arguments, and other mods as external input that may require validation.
- When invalid input is detected, choose an appropriate response according to the intended behavior, such as rejection, warning, or a safe fallback.
- Do not unconditionally replace invalid input with default values in a way that hides the underlying problem.

## 5. Null Handling

- MUST define whether `null` is an acceptable value for each relevant method or field.
- MUST use `@NonNull` and `@Nullable` annotations wherever explicitly declaring non-nullability or nullability is necessary.
- MUST use the same nullability annotation conventions consistently within a project.
- MUST NOT mix incompatible nullability annotation systems without a clear technical reason.
- MUST NOT introduce a new annotation dependency solely for isolated nullability declarations.
- SHOULD use non-null declarations by default when the chosen annotation system supports that convention.
- Avoid returning `null` when a more explicit representation is appropriate.
- Use `Optional` primarily for return values that may legitimately have no result.
- Do not use `Optional` as a replacement for every nullable field or method parameter.
- Do not use `Optional.get()` without first establishing that a value is present.
- Avoid unnecessary null checks when the contract already guarantees a non-null value.
- When interacting with Minecraft, a mod loader, or other external APIs, account for their nullability contracts and handle nullable values appropriately at the boundary.
- Do not assume that external APIs always return non-null values unless their contracts guarantee it.

## 6. Resource Management

- Use try-with-resources for resources that implement `AutoCloseable`.
- Ensure resources are closed even when an exception occurs.
- Avoid manually managing resource lifecycles when try-with-resources is suitable.
- Keep resource ownership clear.
- Do not close resources owned and managed by another component unless explicitly required.
- Resources owned by Minecraft or the mod loader MUST NOT be closed or released by a mod unless the relevant API explicitly requires it.
- Resources created or acquired and owned by the mod MUST be released at the appropriate time.
- Resources passed to asynchronous operations or callbacks MUST remain valid for the duration of their use.

## 7. Interrupted Operations

- Do not silently discard thread interruption.
- When catching `InterruptedException`, restore the interrupt status with `Thread.currentThread().interrupt()` if the interruption cannot be propagated.
- Propagate `InterruptedException` when the method contract allows it.
- Avoid continuing operations that should stop after an interruption.
- Do not independently change or clear the interrupt status of threads managed by Minecraft, a mod loader, or other frameworks without a clear technical reason.

## 8. Error Types and Recovery

- Distinguish between recoverable failures and failures that prevent an operation from continuing.
- Recover only when the current layer has a valid recovery strategy.
- Avoid retrying operations indefinitely.
- When retrying is necessary, define appropriate retry conditions and limits.
- MUST NOT retry an operation when doing so may cause behavior unintended by the specification or compromise state consistency.
- Before retrying an operation that may have partially executed, consider its side effects and whether repeating it is safe.
- Prefer reporting or propagating an error over retrying when the safety of a retry cannot be established.
- Do not use fallback behavior that silently changes the intended result.
- Use custom exception classes only when they provide meaningful domain-specific information or handling behavior.

## 9. Logging and Reporting

Follow the rules defined in [Logging](logging.md).

Exception handling and logging are related but separate responsibilities. This document defines how errors are handled; the logging guideline defines how diagnostic information is recorded.

- Logging an exception does not replace the need for appropriate exception propagation or recovery.
- Do not suppress an exception merely because it has already been logged.
- Avoid logging the same exception repeatedly across multiple layers unless additional diagnostic context is provided.
- When reporting errors to players, do not expose internal implementation details or stack traces.
- Provide appropriate diagnostic information through logs when additional technical details are needed.

## 10. Error Handling in Asynchronous Operations

- Ensure exceptions from asynchronous operations are not silently lost.
- Handle failures at the appropriate asynchronous boundary.
- Preserve relevant error information when passing failures between threads or callbacks.
- Avoid blocking operations solely to retrieve an exception unless synchronization is required.
- Define how failed asynchronous operations are reported to their callers or users.
- When asynchronous results must be applied to Minecraft state, ensure that the operation is scheduled on the appropriate thread.
- Do not unnecessarily block the main thread or other threads while waiting for asynchronous operations.
- Handle failures caused by cancellation, world shutdown, or other execution environment termination conditions appropriately.

## 11. Testing and Maintenance

- Test expected failure conditions in addition to successful execution.
- Verify that exceptions are propagated, handled, or reported as intended.
- Test recovery behavior when recovery is supported.
- Ensure that error handling does not leave resources or objects in an inconsistent state.
- Verify that the state of affected objects remains consistent after an exception occurs.
- Remove obsolete exception handling when the underlying failure conditions change.
- Update error messages and documentation when behavior changes.
- Update related tests when error handling behavior changes.

Error handling is acceptable when failures remain observable, meaningful, and predictable without adding unnecessary complexity.
