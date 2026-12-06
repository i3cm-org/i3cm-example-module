# 0003 — The module's own identity is a carrier, used only where declared

- Status: accepted
- Date: 2026-12-06 (recorded; in force since the module's first version)

## Context

Some writes belong to the module, not to the person who triggered them: the minute schedule's notes,
or a note stamped "by the system". Module code runs as its caller by default, so the caller's rights
apply. The module needs an identity of its own, without code being able to act as it everywhere.

## Decision

1. The module declares one carrier, `system`, with the profile `writer`. The kernel creates it as
   an agent account when a tenant activates the module.
2. Only `stamp` lists the carrier in `impersonates`. Every other operation runs as its caller and
   cannot switch (the kernel refuses `impersonate` elsewhere, as `stampDenied` shows).
3. The minute schedule writes as this carrier, because the kernel runs schedules as the module's
   first carrier.

## Alternatives considered

- **Module code always runs with full rights:** simple, but the caller's rights would no longer
  limit what a call can do, and the audit trail could not tell the module's writes from the caller's.
- **No own identity:** schedules would have nobody to run as.

## Consequences

- The module's own writes carry the identity `example:system` in the history, separate from writes
  made as the caller.
- What the carrier may do is set by a profile, so a tenant administrator can see and audit it.
