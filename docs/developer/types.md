# Types

## `example:Note`

A short note, written by people or by the module itself. Declared in `i3cm/types/note.ts`.

| Attribute | Type | Required | Notes |
|---|---|---|---|
| `title` | string | yes | `@indexed`: filters and sorting on it use an index |
| `author` | string | no | the module's code sets the account id of the identity that wrote the note |

Display name and description come from `i3cm/i18n/en.ftl`: a note shows its title, and the type
is called "Note".

Like every object, a note gets a new version with every change, lies in a room, and is read and
written only as far as the caller's rights allow.
