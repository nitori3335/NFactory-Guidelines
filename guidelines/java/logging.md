# Java Logging Guidelines

This document defines logging policies for NFactory Java projects.

## 1. Core Principles

- Use the project's configured logging framework for diagnostic output.
- Keep diagnostic logs separate from user-facing messages.
- Include sufficient context to understand the event or failure.
- Avoid redundant, excessively frequent, or meaningless log output.
- Use logging to provide useful information about application behavior, not as a substitute for error handling.

## 2. Output Destinations

- Use the configured logger for application and diagnostic logs.
- Do not use `System.out`, `System.err`, or `printStackTrace()` for ordinary application logging.
- Use player-facing or command-facing message APIs when the intended recipient is a player or command source.
- Do not use diagnostic logs as a replacement for messages that must be shown directly to users.
- Exceptions to these rules require a clear technical reason, such as an external tool or environment that explicitly requires standard output.

## 3. Log Levels

- Use log levels according to the severity and purpose of the message.
- Do not report normal execution as an error.
- Do not use error-level logging for conditions that are expected and safely handled.
- Use warning-level logging for unexpected conditions that do not prevent continued operation.
- Use error-level logging when an operation fails or the application enters an unexpected state that requires attention.
- Use informational logging for significant events that are useful to administrators or developers.
- Use debug or trace logging for detailed diagnostic information that is not normally required.

## 4. Duplicate and Excessive Logging

- Avoid logging the same failure repeatedly at multiple layers without adding useful context.
- Avoid logging inside frequently executed code paths unless the output is necessary and appropriately controlled.
- Do not leave temporary debugging output in production code.
- Avoid logging routine operations when the resulting output does not provide meaningful diagnostic value.
- Consider the impact of repeated messages on log readability and performance.

## 5. Error Context

- Include relevant context when recording an error.
- Preserve the original exception and stack trace when they are needed for diagnosis.
- Avoid logging sensitive or unnecessarily large data.
- Do not log an exception and then silently continue as though the operation succeeded.
- Prefer messages that describe what operation failed and the relevant object or resource involved.

## 6. User-Facing Messages

- Use the appropriate API for the intended recipient.
- Use command feedback APIs, such as `sendSuccess` and `sendFailure`, for command execution results when applicable.
- Use player message APIs, such as `sendSystemMessage`, for messages intended to be displayed directly to a player.
- Do not send internal diagnostic details or stack traces to players.
- Do not use player-facing messages as a substitute for recording important diagnostic information.

## 7. Design Review

When reviewing logging, consider:

- Is the configured logger used consistently?
- Is the output destination appropriate?
- Is the log level appropriate?
- Does the message provide useful diagnostic context?
- Is the same event already logged elsewhere?
- Could the output occur excessively frequently?
- Is internal diagnostic information being exposed to users unnecessarily?

Logging is acceptable when it provides useful diagnostic information without producing unnecessary noise or confusing internal logs with user-facing messages.
