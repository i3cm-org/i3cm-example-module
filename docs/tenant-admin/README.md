# Tenant administration

## Profile

| Profile | Rights | For |
|---|---|---|
| `example:writer` | `read`, `write`, `create`, `delete` on `example:Note` | people or agents who work with notes |

Assign it like any profile:

```sh
curl -X POST -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
     -d '{"profile": "example:writer", "carrier": "<group or account id>"}' $SERVER/v1/assignments
```

The carrier `example:system` holds this profile from activation on. It is the module's own
identity; do not use it for people.

## Room

The module brings the room `example`. In kernels up to 0.11 the profile's right is declared at the
root room and covers notes everywhere.

**On the kernel's 0.12 branch (not released):** rights act at rooms, and an assignment can name a room (`room` in
`POST /v1/assignments`). The profile then covers only the notes in that room and below it. A profile
with conditions or minus rights is refused when the module is loaded; this profile has neither.
