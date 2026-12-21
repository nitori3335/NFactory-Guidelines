# Java Logging Guidelines

This document defines logging policies for NFactory Java projects.

## 1. Core Principles

- MUST use the project's configured logging framework for application and diagnostic output.
- MUST keep diagnostic logs separate from user-facing messages.
- MUST include the minimum information necessary to understand an event or identify the cause of a failure.
- SHOULD avoid redundant, excessively frequent, or meaningless log output.
- MUST NOT use logging as a substitute for proper error handling.

## 2. Output Destinations

- MUST use the configured logger for application and diagnostic logs.
- MUST NOT use `System.out`, `System.err`, or `printStackTrace()` for ordinary application logging.
- MUST use player-facing or command-facing message APIs when the intended recipient is a player or command source.
- MUST NOT use diagnostic logs as a replacement for messages that must be shown directly to users.
- MAY deviate from these rules when there is a clear technical reason, such as an external tool or environment that explicitly requires standard output.

## 3. Log Levels

Use log levels according to the severity and purpose of the message.

| Level | Purpose |
|---|---|
| TRACE | Very detailed internal execution tracing |
| DEBUG | Development and troubleshooting information |
| INFO | Significant events during normal operation |
| WARN | Unexpected conditions that do not prevent continued operation |
| ERROR | Operation failures or unexpected states requiring attention |

Additional rules:

- MUST NOT report normal execution as an error.
- MUST NOT use error-level logging for conditions that are expected and safely handled.
- SHOULD use warning-level logging for unexpected conditions that do not prevent continued operation.
- SHOULD use error-level logging when an operation fails or the application enters an unexpected state that requires attention.
- SHOULD use informational logging for significant events useful to administrators or developers.
- SHOULD use debug or trace logging for detailed diagnostic information that is not normally required.

### Log File Destinations

- SHOULD use `latest.log` for normal operational information and important diagnostic messages.
- SHOULD use `debug.log` for detailed diagnostic information.
- SHOULD use appropriate log levels and the configured logging framework to control which messages appear in each output.
- MUST NOT introduce custom log files or logging systems when the existing logging configuration is sufficient.

## 4. Duplicate and Excessive Logging

- SHOULD avoid logging the same failure repeatedly at multiple layers without adding useful context.
- SHOULD avoid logging inside frequently executed code paths unless the output is necessary and appropriately controlled.
- MUST NOT leave unnecessary temporary debugging output in production code.
- SHOULD avoid logging routine operations when the resulting output does not provide meaningful diagnostic value.
- SHOULD consider the impact of repeated messages on log readability and performance.

### Diagnostic Logging

- MAY retain diagnostic logs in production when they provide useful information for troubleshooting during normal gameplay.
- SHOULD keep diagnostic logs limited to meaningful events, such as mod compatibility issues, unusual errors, and unexpected states.
- SHOULD avoid logs that are generated frequently during normal gameplay.

### Temporary Debug Logging

- MAY temporarily introduce high-frequency debug logs when necessary for investigating complex behavior.
- MUST limit temporary debug output to 100 lines per investigation.
- MUST remove temporary debug logs after the investigation is complete.
- SHOULD prefer targeted logging over repeated or broad output.

## 5. Error Context

- MUST NOT silently swallow exceptions.
- MUST handle caught exceptions appropriately, including logging, propagation, or recovery when necessary.
- MUST include the minimum information necessary to identify the cause of an error.
- SHOULD identify the failed operation and relevant object or resource.
- SHOULD preserve the original exception and stack trace when necessary for diagnosis.
- MUST NOT log sensitive or unnecessarily large data.
- MUST NOT continue as though an operation succeeded after it has failed.

## 6. User-Facing Messages

- MUST use the appropriate API for the intended recipient.
- MUST use the command feedback APIs provided by the target environment for command execution results.
- MUST use the appropriate player message APIs for messages intended to be displayed directly to a player.
- MUST keep player-facing error messages concise and limited to essential information.
- MUST NOT expose internal exception details, stack traces, or implementation-specific information in player-facing messages.
- MUST NOT use player-facing messages as a substitute for recording important diagnostic information.
- SHOULD provide actionable information when the player can resolve the issue.
- SHOULD direct players to logs or other diagnostic resources when additional technical information is necessary.

Logging is acceptable when it provides useful diagnostic information without producing unnecessary noise or confusing internal logs with user-facing messages.
