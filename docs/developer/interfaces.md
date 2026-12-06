# Interfaces

The code is a WebAssembly component of the world `module` in the package `i3cm:module@0.6.0`
(`wit/module.wit`, a copy of the kernel's file). The kernel offers one resource, `connection`; the
component exports one function, `run`.

```wit
world module {
  import host;
  export run: func(conn: borrow<connection>, op: string, params: string) -> result<string, string>;
}
```

## `connection`

| Function | Does | Used by |
|---|---|---|
| `me()` | the account id this handle acts as | `greet`, `stamp`, notes' `author` |
| `get(id)` | one object as JSON, as far as the identity may read it | `addNote` |
| `query(type, filter)` | objects of a type whose own attributes equal `filter` | – |
| `order(ops)` | applies operations (same JSON form as `POST /v1/orders`) in the open order; returns `{local name: id}` for created objects; any error aborts the whole order | `addNote`, `stamp`, `tick`, `crash` |
| `call(op, params)` | calls an operation of a module through the kernel, same order, same identity | `callGreet` |
| `impersonate(carrier)` | a new handle acting as a carrier of this module; only in operations declared with `impersonates` | `stamp`, `stampDenied` |

Everything is passed as JSON strings, so the code depends only on `wit-bindgen` and `serde_json`.

## Versions of the interface

A module pins the interface version it was built with by its copy in `wit/`. This copy is
`i3cm:module@0.6.0`. Later kernels offer newer versions of the interface: they add, among others,
`may` for a rights question, functions for rooms, uploads and content, and `hint` and `status` in
module errors. The maintained copy of this module in the kernel repository uses them.
