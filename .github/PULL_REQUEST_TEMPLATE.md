## Summary

Describe the purpose and scope of this change.

## Changes

- 

## Review Checklist

### General

- [ ] The change follows the applicable NFactory guidelines.
- [ ] No unnecessary abstractions, dependencies, or complexity were introduced.
- [ ] Existing behavior is preserved unless a behavior change is intended.
- [ ] Documentation and examples are updated when necessary.

### Java

- [ ] Naming and coding conventions are followed.
- [ ] Error handling is appropriate and does not silently suppress failures.
- [ ] Logging uses appropriate destinations and levels.
- [ ] Nullability contracts are clear.
- [ ] Thread safety is considered where applicable.

### Minecraft Architecture

- [ ] Responsibilities are clearly separated.
- [ ] Registration and lifecycle operations are handled consistently.
- [ ] Client/server separation is safe.
- [ ] Network input is validated on the server.
- [ ] External dependencies and optional integrations are handled correctly.

### Mixin

- [ ] Mixin is necessary and no suitable existing API is available.
- [ ] The injection point is as narrow as practical.
- [ ] Injection point stability across supported Minecraft and mod-loader versions has been considered.
- [ ] Newly introduced members follow naming conventions and use `@Unique` where required.
- [ ] Compatibility with other Mixins and mods has been considered.
- [ ] `@Overwrite` is not used, or no other technically viable approach exists and the exception is documented.
- [ ] Client/server loading constraints are respected.

### Package Structure

- [ ] Each package has a clear responsibility.
- [ ] The package hierarchy is not deeper than necessary.
- [ ] Package dependencies are understandable.
- [ ] Client-only and Mixin implementations are placed appropriately.

## Testing

Describe the tests or manual verification performed.

## Additional Notes

Add compatibility concerns, known limitations, or other relevant information.
