# Developer reference

| Page | Content |
|---|---|
| [types.md](types.md) | The type `example:Note` |
| [operations.md](operations.md) | Every operation: parameters, result, what it shows |
| [hooks-and-schedules.md](hooks-and-schedules.md) | The `create` hook and the minute schedule |
| [interfaces.md](interfaces.md) | The WIT interface the code uses |
| [building.md](building.md) | Building, packing, signing, releasing |

To start a module of your own, copy this repository, rename the namespace `example` in
`i3cm/module.ts`, `i3cm/types/` and `i3cm/i18n/`, and replace the operations in `ops/src/lib.rs`.
