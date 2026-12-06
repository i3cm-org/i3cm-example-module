# Architecture

A module has two parts, and the kernel reads both.

```
i3cm/            declarative part, read by the type compiler typecat
  module.ts        name, required modules, rooms, profiles, carriers, operations, hooks, schedules
  types/note.ts    the type example:Note
  i18n/en.ftl      display name and description of the type
ops/             the module code: one Rust crate, built as a WebAssembly component
  src/lib.rs       the function `run`, which dispatches every operation by name
wit/module.wit   the interface between kernel and code (a copy of the kernel's WIT world)
```

## Declarative part

`typecat` compiles `i3cm/` together with the kernel's own types into the catalog the kernel loads.
Nothing in this part runs. It tells the kernel:

- **Types:** `example:Note` with an indexed `title` and an optional `author`.
- **Rooms:** the module brings the room `example`, created below the tenant's root room when the
  module is activated.
- **Profiles:** `example:writer` grants `read`, `write`, `create` and `delete` on notes.
- **Carriers:** `example:system`, an agent account the kernel creates on activation. It holds the
  profile `writer` and is the module's own identity.
- **Operations:** nine names the code answers to (see
  [developer/operations.md](developer/operations.md)).
- **Hooks:** `checkNote` runs before a note is created and may refuse it.
- **Schedules:** `tick` runs every minute.

## Code

All operations, the hook and the schedule are one component with one entry point
([decisions/0001](decisions/0001-one-component-operations-by-name.md)). The kernel calls it and
passes:

- a **connection**, a handle on the open order, acting as one identity;
- the **operation name**;
- the **parameters** as JSON.

The code answers with JSON or an error. All reads and writes go through the connection, so they
are checked against the identity's rights and belong to the caller's order. When the order fails,
nothing the code wrote stays.

```
caller ── POST /v1/modules/example/ops/addNote ──▶ kernel ──▶ run(conn, "addNote", params)
                                              │            │ conn.order([create example:Note])
                                              │◀───────────┘ conn.get(id)
                                              └── one transaction, one new version per object
```

The code has no network, file system or clock of its own. What it may do is exactly what the
connection offers: `me`, `get`, `query`, `order`, `call` and `impersonate`
([developer/interfaces.md](developer/interfaces.md)).

## Identities

An operation runs as its **caller**. Only operations declared with `impersonates` may switch to a
carrier of the module. `stamp` uses this to write a note as `example:system`, whatever the caller
may write ([decisions/0003](decisions/0003-own-identity-as-a-carrier.md)).

A `before` hook gets a read-only handle: it checks and may refuse, but it does not write. The
kernel also offers `after` hooks that may write; this example has none
([decisions/0004](decisions/0004-before-hooks-check-and-do-not-write.md)).

## Limits the kernel enforces

- An order of module code (operation, hook, schedule) gets a fixed time budget of 10 seconds. Code
  that runs longer (the operation `spin`) is stopped, and the order fails with `module.timeout`.
- A panic in the code (the operation `crash`) aborts the order. What it wrote before is rolled
  back, and the caller gets `module.trap`.
