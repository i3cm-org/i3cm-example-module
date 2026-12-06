# Documentation of the example module

The `example` module is the smallest complete i3cm module. It exists to show, in under two hundred
lines, every part a module can bring: types, a profile, a carrier, operations, a hook and a
schedule, with its code as a WebAssembly component written in Rust.

| Reader | Start with |
|---|---|
| Someone who wants to understand how a module is put together | [architecture.md](architecture.md) |
| A module author who copies it as a starting point | [developer/](developer/README.md) |
| An operator who installs it | [operator/](operator/README.md) |
| A tenant administrator who gives people access | [tenant-admin/](tenant-admin/README.md) |
| Anyone who wants to know why it is built this way | [decisions/](decisions/README.md) |

The concepts behind modules (objects, versions, rooms, rights, orders) are explained in the
kernel's documentation: [i3cm-base/docs](https://github.com/i3cm-org/i3cm-base/tree/main/docs),
in particular [modules.md](https://github.com/i3cm-org/i3cm-base/blob/main/docs/developer/modules.md).

## Status

This repository holds the module as it was built for kernel 0.6, against the module interface
`i3cm:module@0.6.0`. These pages describe exactly that code.

The kernel repository keeps a larger, maintained version of the same module in
[`examples/example-module`](https://github.com/i3cm-org/i3cm-base/tree/main/examples/example-module).
It adds documents, labels, templates, a view, data sources, filters, lifecycle hooks and uploads,
and it is the one the kernel's tests load. **Open question:** whether this repository will follow
that version or stay a minimal starting point has not been decided yet.

Kernel 0.12 is being built. Where it changes what a module has to declare, the pages say so and
mark it as **on the 0.12 branch, not released**.
