# Operations

Operations are called as `POST /v1/modules/example/ops/<name>` with a JSON body, or from other
module code with `conn.call("example:<name>", params)`. They run as the caller, in the caller's order.

| Operation | Parameters | Result | Shows |
|---|---|---|---|
| `greet` | `name` (optional) | `{"hello": name or "world", "me": <account id>}` | the smallest operation; `me` names the identity |
| `addNote` | `title` | `{"id", "readBack"}` | writing with `order` and reading back with `get` in the same order |
| `stamp` | `title` | `{"id", "as", "caller"}` | `impersonate`: the note is written as the carrier `example:system` |
| `stampDenied` | – | `module.impersonate_denied` (404) | an operation without `impersonates` cannot switch identity |
| `callGreet` | – | the result of `greet` with `name: "nested"` | calling another operation through the kernel, same order and identity |
| `checkNote` | the hook's operation | `{}` or an error | used as the `create` hook, see [hooks-and-schedules.md](hooks-and-schedules.md) |
| `tick` | `scheduled` | `{"id"}` | used by the schedule: writes a note "tick <time>" |
| `crash` | – | `module.trap` | a panic after a write: the write is rolled back with the order |
| `spin` | – | `module.timeout` | an endless loop: the kernel stops it at the order's deadline |

The kernel calls only operations declared in `module.ts`. Any other name is refused with
`module.unknown_operation` (404) before the code runs. The code's own `unknown operation <name>`
branch is only a safeguard.

## Errors from the code

Code returns an error as JSON with `error_id`, `description` and `params`. Plain text instead becomes the kernel error `module.error` (400). `checkNote` uses the
JSON form:

```json
{"error_id": "example.forbidden_title", "description": "titles must not contain 'forbidden'", "params": {"title": "…"}}
```

The kernel passes such an error to the caller and aborts the order.
