# Hooks and schedules

## Hook `checkNote`

```ts
{ type: "example:Note", on: "create", phase: "before", op: "checkNote" }
```

Runs before a note is created, in every order that creates one: through the API, through FUSE, or
from module code. It receives the create operation as `params.op` and reads the title from
`op.types["example:Note"].title`.

- A title containing `forbidden` is refused with `example.forbidden_title`. The order fails, and
  nothing of it is written.
- A title containing `hookwrite` makes the hook try to write. The kernel refuses this, because
  `before` hooks get read-only handles (`module.read_only`), and the hook passes that error on. The case exists to test
  that rule.
- Every other title passes (`{}`).

## Schedule `tick`

```ts
{ op: "tick", rrule: "FREQ=MINUTELY" }
```

Every minute the kernel runs `tick` in each tenant, as the module's first carrier
(`example:system`), with the planned time in `params.scheduled`. `tick`
writes a note "tick <time>". Each occurrence runs exactly once, even with several server
containers. In a development tenant the administrator can run it once on demand with
`POST /v1/modules/example/schedules/tick/run`.

**Note for operators:** with the module active, every tenant gets one new note per minute (1,440
a day). The module is meant for development and tests, not for a productive tenant.

## On the kernel's 0.12 branch (not released)

- Hooks for `freeze` (phases `before` and `commit`); the example does not use them.
- A hook's `may` can also ask for `freeze`, `derive` and `history`.
