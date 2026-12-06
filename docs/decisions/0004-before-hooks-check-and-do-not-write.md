# 0004 — Before hooks check and do not write

- Status: accepted
- Date: 2026-12-06 (recorded; in force since the module's first version)

## Context

`checkNote` runs before every note is created, in orders of people, agents, FUSE and other modules.
A check that also writes would add changes to orders whose authors did not ask for them, and two
modules' hooks could feed each other.

## Decision

1. The module checks notes with a `before` hook. It only reads the planned operation and refuses
   with a JSON error (`example.forbidden_title`). It never changes the note.
2. The module keeps a test case (`hookwrite`) that shows the kernel's rule: a write from a `before`
   hook is refused, because such hooks get a read-only handle.
3. The module has no `after` hook. Writing in reaction to a change would belong there.

## Alternatives considered

- **A hook that fixes the title instead of refusing it:** convenient, but the caller would get a
  different object than the one sent, without being told.

## Consequences

- A refused note fails the whole order. The caller sees the module's error with its `params`.
- Checks stay cheap and free of side effects, so the kernel can run them at every create.
