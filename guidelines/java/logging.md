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
- SHOULD use appropriate log levels and the configured logging framework to control which messages appear in
