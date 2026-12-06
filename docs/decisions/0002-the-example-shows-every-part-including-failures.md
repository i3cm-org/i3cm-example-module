# 0002 — The example shows every part of a module, failures included

- Status: accepted
- Date: 2026-12-06 (recorded; in force since the module's first version)

## Context

The example serves two readers: module authors who want a template, and the kernel's tests, which
need a real module to check the module interface. A template alone would show only the happy path.

## Decision

1. The module uses each kind of declaration once: type, room, profile, carrier, operation, hook and
   schedule.
2. It also contains operations that fail on purpose, each showing one rule of the kernel:
   - `crash`: a panic rolls back what the order wrote;
   - `spin`: the order's time budget stops endless code;
   - `stampDenied`: switching identity needs a declaration;
   - the `hookwrite` title: before hooks cannot write.
3. Each operation stays small enough to read in a minute.

## Alternatives considered

- **A realistic business module:** better as a showcase, but too large to copy as a starting point.
  It would also hide the rules among business logic.
- **Failure cases only in the kernel's test suite:** authors would not see what happens when their
  code panics or loops.

## Consequences

- The module is not meant for productive tenants: its schedule writes a note every minute, and two
  operations always fail. The operator guide says so.
- Whoever copies it removes `crash`, `spin`, `stampDenied` and the test branches of `checkNote`.
