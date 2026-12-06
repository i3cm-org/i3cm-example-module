# Operator guide

## Install

```sh
i3cm-server module install example-<version>.tar.gz --trusted <public key>
```

The kernel checks the package's signature against the trusted key and every file against the
package's checksums. How installed packages, versions and trusted keys are handled is described in
the kernel's [modules.md](https://github.com/i3cm-org/i3cm-base/blob/main/docs/developer/modules.md#packaging-and-signing).

A tenant activates it with `POST /v1/modules/example/activate` (`?dry_run=true` shows what would
happen). The kernel then:

- creates the room `example` and the profile `example:writer`;
- creates the carrier `example:system`, an agent account with the profile `example:writer`;
- runs the schedule `tick` in that tenant from then on.

## What to expect at runtime

- **One note per minute per tenant** from the schedule (see
  [hooks-and-schedules](../developer/hooks-and-schedules.md)). Do not activate the module in a
  productive tenant.
- The operations `crash` and `spin` fail on purpose (`module.trap`, `module.timeout`). They show up
  in the logs as module errors when someone calls them.

## Configuration

The module has no configuration of its own. The limits of module code, such as the fixed 10-second
budget per order, are the kernel's, listed under "Limits" in its
[API reference](https://github.com/i3cm-org/i3cm-base/blob/main/docs/developer/api.md).
