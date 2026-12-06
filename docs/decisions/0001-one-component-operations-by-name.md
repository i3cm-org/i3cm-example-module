# 0001 — One component, operations dispatched by name

- Status: accepted
- Date: 2026-12-06 (recorded; in force since the module's first version)

## Context

A module brings several operations, hooks and schedules. The kernel's WIT world exports a single
function, `run(conn, op, params)`. A module could still be split into several components, one per
operation, or keep all code in one.

## Decision

1. All code of the module is one WebAssembly component, built from one Rust crate (`ops/`).
2. `run` dispatches on the operation name. Hooks and schedules name the operation they run (`op`),
   so they go through the same entry point.
3. Parameters and results are JSON strings. The crate depends only on `wit-bindgen` and
   `serde_json`.

## Alternatives considered

- **One component per operation:** more files to build, sign and load, and shared helpers (such as
  `note()`) would be duplicated or need a library crate.
- **Typed WIT interfaces per operation:** every new operation would change the WIT world and
  require a new kernel. JSON keeps the interface stable.

## Consequences

- Adding an operation means one entry in `module.ts` and one `match` arm.
- Parameters are not checked by the compiler. The code must read them defensively, as the example
  does with `unwrap_or`.
