# Java Error Handling Guidelines

This document defines error handling rules for Java code in NFactory projects.

## 1. Core Principles

- Handle errors explicitly and predictably.
- Prefer clear error handling over silently ignoring failures.
- Handle errors at the layer that has enough context to make an appropriate decision.
- Preserve the original cause of an error when propagating or wrapping exceptions.
- Avoid introducing unnecessary complexity into normal execution paths.
- Do not use exceptions as a substitute for ordinary control flow.

## 2. Exception Handling

- Catch exceptions only when there is a meaningful action to take.
- Avoid catching exceptions merely to prevent a method from terminating.
- Do not silently ignore exceptions.
- Avoid overly broad exception catches such as `catch (Exception)` or `catch (Throwable)` unless there is a specific and justified reason.
- Catch the most specific exception type that can be handled appropriately.
- Do not catch errors that the current layer cannot meaningfully recover from.
- Keep `try` blocks as small as practical.

## 3. Exception Propagation

- Allow exceptions to propagate when the current layer cannot handle them appropriately.
- Do not catch and rethrow an exception without adding meaningful context or performing necessary cleanup.
- When wrapping an exception, preserve the original cause.
- Avoid replacing a meaningful exception with a generic exception that loses diagnostic information.
- Use exception types that accurately represent the failure.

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

## 5. Null Handling

- Define whether `null` is an acceptable value for each relevant method or field.
- Avoid returning `null` when a more explicit representation is appropriate.
- Use `Optional` primarily for return values that may legitimately have no result.
- Do not use `Optional` as a replacement for every nullable field or method parameter.
- Do not use `Optional.get()` without first establishing that a value is present.
- Avoid unnecessary null checks when the contract already guarantees a non-null value.

## 6. Resource Management

- Use try-with-resources for resources that implement `AutoCloseable`.
- Ensure resources are closed even when an exception occurs.
- Avoid manually managing resource lifecycles when try-with-resources is suitable.
- Keep resource ownership clear.
- Do not close resources owned and managed by another component unless explicitly required.

## 7. Interrupted Operations

- Do not silently discard thread interruption.
- When catching `InterruptedException`, restore the interrupt status with `Thread.currentThread().interrupt()` if the interruption cannot be propagated.
- Propagate `InterruptedException` when the method contract allows it.
- Avoid continuing operations that should stop after an interruption.

## 8. Error Types and Recovery

- Distinguish between recoverable failures and failures that prevent an operation from continuing.
- Recover only when the current layer has a valid recovery strategy.
- Avoid retrying operations indefinitely.
- When retrying is necessary, define appropriate retry conditions and limits.
- Do not use fallback behavior that silently changes the intended result.
- Use custom exception classes only when they provide meaningful domain-specific information or handling behavior.

## 9. Logging and Reporting

- Log an exception when the current layer is responsible for handling or reporting the failure.
- Avoid logging the same exception repeatedly at multiple layers.
- Include relevant context without exposing sensitive information.
- Preserve stack traces when they are necessary for diagnosis.
- Do not log an exception and then silently continue as though the operation succeeded.
- Use appropriate logging levels according to the severity and expected impact of the failure.

## 10. Error Handling in Asynchronous Operations

- Ensure exceptions from asynchronous operations are not silently lost.
- Handle failures at the appropriate asynchronous boundary.
- Preserve relevant error information when passing failures between threads or callbacks.
- Avoid blocking operations solely to retrieve an exception unless synchronization is required.
- Define how failed asynchronous operations are reported to their callers or users.

## 11. Minecraft and Mod-Specific Considerations

- Follow Minecraft and Forge API contracts when handling their exceptions and failure states.
- Do not suppress exceptions from registries, resource loading, networking, or lifecycle operations without a justified recovery strategy.
- Avoid allowing invalid configuration or persistent data to cause uncontrolled failures.
- Validate data loaded from external sources, including configuration files, NBT, and network packets.
- Keep client-facing error reporting separate from internal diagnostic logging.
- Do not assume that an operation executed on the logical client is also valid on the logical server, or vice versa.
- Avoid introducing exception handling that hides an incorrect lifecycle or side-loading design.

## 12. Testing and Maintenance

- Test expected failure conditions in addition to successful execution.
- Verify that exceptions are propagated, handled, or reported as intended.
- Test recovery behavior when recovery is supported.
- Ensure that error handling does not leave resources or objects in an inconsistent state.
- Remove obsolete exception handling when the underlying failure conditions change.
- Update error messages and documentation when behavior changes.

## 13. Design Review

When reviewing error handling, consider:

- Is the failure handled at the appropriate layer?
- Is the exception type appropriate?
- Is the original cause preserved?
- Could the exception be propagated instead of caught?
- Is any exception being silently ignored?
- Is recovery behavior valid and predictable?
- Are resources and thread interruption handled correctly?
- Could the handling conceal an underlying design problem?

Error handling is acceptable when failures remain observable, meaningful, and predictable without adding unnecessary complexity.
