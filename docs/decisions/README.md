# Decisions

Design decisions of the example module, one note each, in the form of
[0000-template.md](0000-template.md). A note is never rewritten after it is accepted; a later
decision supersedes it with a new note.

| No. | Decision | Status |
|---|---|---|
| [0001](0001-one-component-operations-by-name.md) | One component, operations dispatched by name | accepted |
| [0002](0002-the-example-shows-every-part-including-failures.md) | The example shows every part of a module, failures included | accepted |
| [0003](0003-own-identity-as-a-carrier.md) | The module's own identity is a carrier, used only where declared | accepted |
| [0004](0004-before-hooks-check-and-do-not-write.md) | Before hooks check and do not write | accepted |

## Decisions of the kernel this module follows

The module does not decide these itself; the kernel's notes apply:

- [module code as WebAssembly](https://github.com/i3cm-org/i3cm-base/blob/main/docs/decisions/0002-module-code-as-webassembly.md)
- [types in TypeScript](https://github.com/i3cm-org/i3cm-base/blob/main/docs/decisions/0003-types-in-typescript.md)
- [rights from profiles](https://github.com/i3cm-org/i3cm-base/blob/main/docs/decisions/0004-rights-from-profiles.md)
- [signed module packages](https://github.com/i3cm-org/i3cm-base/blob/main/docs/decisions/0007-signed-module-packages.md)
- [errors name the next step](https://github.com/i3cm-org/i3cm-base/blob/main/docs/decisions/0010-errors-name-the-next-step.md)
- [generators with origin and identity](https://github.com/i3cm-org/i3cm-base/blob/main/docs/decisions/0013-generators-with-origin-and-identity.md)

## Open questions

- **Which version this repository holds.** The kernel repository keeps a larger, maintained copy of
  this module in `examples/example-module`. It is open whether this repository follows that copy or
  stays the minimal starting point it is now.
