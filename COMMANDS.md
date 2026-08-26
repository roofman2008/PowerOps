# PowerOps Command Reference

This reference organizes the current PowerOps commands by operator task. The installed Service owns the live command catalog, so use `powerops help` when a package version differs from this document.

## Command shape

```text
powerops <area> <type> <command> [arguments] [options]
```

Examples:

```console
powerops help node vm migrate
powerops device network list --output table
powerops authority vcenter get office-vcenter
powerops orchestration status --json
```

Arguments are positional. Options use lowercase kebab-case names. Boolean options are presence-only flags unless help explicitly shows a value.

## Global output and language

| Option | Meaning |
|---|---|
| `--output human` | Normal human-readable output. |
| `--output table` | Table-preferred human output for list-shaped results. |
| `--output json` | Service-shaped JSON with sensitive values redacted. |
| `--json` | Shortcut for `--output json`. |
| `--culture <name>` | Human-message culture. Supported resources are `en`, `fr`, and `de`; regional forms such as `fr-FR` and `de-DE` resolve to their supported language. |

`--culture` may appear before or after the command. It changes human messages and help, not command names, identifiers, JSON fields, protocol values, dates, or numeric parsing.

`--format` is retired and unsupported. Use `--output human|table|json` or `--json`.

## Protected input

Use these CLI input patterns:

| Need | Interactive | Unattended |
|---|---|---|
| Master password | `--masterpassword` | `--masterpassword-env <env-var-name>` |
| Provider or Node password | `--password` | `--password-env <env-var-name>` |
| Authority secret | `--secret` | `--secret-env <env-var-name>` |

Bare interactive options open a masked prompt. Environment options take the name of an environment variable, not its value. The CLI reads the value locally and does not send the environment-variable name as the credential.

Do not put secrets directly in arguments. Use only one input method for each secret.

## Help, completion, and interactive mode

| Command | Purpose |
|---|---|
| `powerops help` | Task-first start page. |
| `powerops help --all` | Compact full command catalog. |
| `powerops help workflows` | Scenario-oriented workflow help. |
| `powerops help examples` | Common command examples. |
| `powerops help <area>` | Help for one area, such as `device` or `node`. |
| `powerops help <area> <type> <command>` | Exact command usage, arguments, options, configuration, examples, output, and related commands. |
| `powerops help <area> <type> <command> --<option>` | Accepted values and examples for one option. |
| `powerops completion script powershell|bash|zsh` | Print completion content for the selected shell. |
| `powerops repl` | Start the interactive PowerOps prompt with history and completion. |

For machine-readable help:

```console
powerops help --output json
powerops help node vm migrate --json
```

## License

License commands remain available before a normal PowerOps entitlement is active.

| Command | Purpose |
|---|---|
| `license fingerprint` | Show the hashed machine fingerprint used for offline licensing. Raw hardware identifiers are not returned. |
| `license start-trial` | Start the local, machine-bound 90-day trial. Starting again does not reset an expired trial. |
| `license set --file <path>` | Verify and install an offline signed license file. |
| `license status` | Show edition, expiry, machine match, secondary evidence status, and warnings. |

Examples:

```console
powerops license fingerprint --output json
powerops license set --file <license-file-path>
powerops license status
```

## Configuration

| Command | Important arguments and options | Purpose |
|---|---|---|
| `config list` | `--filter`, `--encrypted`, `--unencrypted`, `--sort-by`, `--offset`, `--limit`, `--masterpassword` | List runtime configuration with sensitive values protected. |
| `config get <key>` | `--masterpassword` | Read one configuration value or its safe representation. |
| `config set <key> <value>` | `--description`, `--encrypted`, `--masterpassword` | Create or update a runtime key. Protected key families require authorization. |
| `config enable-encryption` | `--masterpassword` | Enable the master-password encryption workflow. |
| `config disable-encryption` | `--masterpassword` | Disable encryption through the protected workflow. |

Direct writes to `encryption.*` are rejected. Use the encryption commands. Changes to `tcpServer.*` and `orchestrator.*` require master-password authorization.

See [Configuration](CONFIGURATION.md) before changing startup-only keys.

## Database

| Command | Purpose |
|---|---|
| `database backup --path <path>` | Export the PowerOps data model to the selected backup file. |
| `database restore <path>` | Validate and restore a backup into the current database. |
| `database restore <path> --clear-existing` | Clear existing data as part of restore. This is destructive without a usable backup. |

Always verify the path and preserve the current database before restore.

## Logs

| Command | Options | Purpose |
|---|---|---|
| `logs follow` | `--source all|service|orchestration`, `--tail <count>` | Follow live Service and orchestration log frames over the existing TLS connection. |

Examples:

```console
powerops logs follow --source service --tail 50
powerops logs follow --source orchestration --output json
```

## Authorities

Authority providers are:

```text
aws  azure  linode  vcenter
```

Use this shape:

```text
powerops authority <provider> <command> ...
```

Every Authority provider exposes the following command set:

| Command | Important arguments and options | Purpose |
|---|---|---|
| `list` | `--filter`, `--enabled`, `--disabled`, `--available`, `--unavailable`, sorting and paging | List Authorities for that provider. |
| `create <name> --auth <mode>` | `--endpoint`, `--scope`, `--profile`, `--description`, `--skip-tls-validation`, `--disabled` | Register an Authority. Required connection fields and authentication modes vary by provider; inspect exact help. |
| `update <name>` | `--new-name`, `--description`, `--endpoint`, `--scope`, `--profile`, `--auth`, `--validate-tls`, `--enabled` | Update connection metadata. |
| `credentials <name>` | `--principal`, `--secret` or `--secret-env`, `--clear`, `--masterpassword` | Store, replace, or clear encrypted Authority credentials. |
| `probe <name>` | `--masterpassword` | Authenticate and record observed provider identity, version, and capabilities. |
| `get <name>` | none | Read connection, observed profile, and credential-presence metadata. |
| `discover <name>` | `--resources all|nodes|vms`, `--masterpassword` | Read provider inventory without persisting it. |
| `sync <name>` | `--resources all|nodes|vms`, `--masterpassword` | Upsert discovered resources and report missing resources without implicit deletion. |
| `rebind <name>` | `--provider-identity <identity>`, `--masterpassword` | Explicitly accept a changed provider identity after verification. Referenced Authorities cannot be rebound. |
| `remove <name>` | none | Remove an Authority that is not referenced by managed resources. |

Example:

```console
powerops authority vcenter create office-vcenter --endpoint <vcenter-url> --auth UsernamePassword
powerops authority vcenter credentials office-vcenter --principal <account-name> --secret --masterpassword
powerops authority vcenter probe office-vcenter --masterpassword
powerops authority vcenter discover office-vcenter --resources all --masterpassword
```

`--skip-tls-validation` weakens trust verification. Use it only for an explicitly trusted isolated lab endpoint.

## Devices

### Network Devices

| Command | Important arguments and options | Purpose |
|---|---|---|
| `device network list` | `--filter`, `--type`, `--vendor`, `--enabled`, `--disabled`, `--online-only`, `--offline-only`, sorting and paging | List network inventory. |
| `device network get <name>` | none | Read one network Device. |
| `device network scan --interface <name>` | `--update-inventory` | Scan usable IPv4 prefixes owned by one local interface; optionally upsert results. |
| `device network monitor` | none | Probe configured network Devices and update reachability state. |
| `device network create <name> <ip-address> <mac-address>` | `--type`, `--description`, `--hostname`, `--vendor`, `--wol`, `--enabled`, `--disabled` | Add a network Device. |
| `device network update <name>` | `--newname`, `--description`, `--type`, `--mac`, `--ip`, `--hostname`, `--vendor`, `--wol`, `--no-wol`, `--enabled`, `--disabled` | Update a network Device. |
| `device network remove <name>` | `--force` | Remove an unreferenced network Device. `--force` bypasses confirmation; it does not erase live Node or outage-history references. |

Network scan accepts an interface name, not a positional CIDR. It does not scan routed downstream networks that the selected interface does not own.

### HTTP Devices

| Command | Purpose |
|---|---|
| `device http list` | List HTTP Device definitions; supports filtering, enabled/disabled selection, offset, and limit. |
| `device http get <name>` | Read one HTTP Device definition. |
| `device http create <name> <base-url>` | Create a definition with method, headers, query, body, auth configuration key, TLS/redirect policy, timeout, proxy, retry, and response-size options. |
| `device http update <name>` | Update the same connection and request fields. |
| `device http remove <name>` | Remove a definition. |

`--allow-invalid-tls` weakens endpoint validation. Use it only when the target and risk are explicitly understood.

### SSH Devices

| Command | Purpose |
|---|---|
| `device ssh list` | List SSH Device definitions. |
| `device ssh get <name>` | Read one SSH Device definition. |
| `device ssh create <name>` | Create a definition using `--hostname` or `--ip`, plus optional port, username, credential-key, SSH-key, timeout, description, and disabled options. |
| `device ssh update <name>` | Update an SSH Device definition. |
| `device ssh remove <name>` | Remove a definition. |

Reference protected credentials through configuration keys. Do not put a private key or password in a Device argument.

### USB and serial Devices

USB and serial commands manage inventory definitions. Real USB and serial command execution is not currently available.

| Type | Commands | Main fields |
|---|---|---|
| USB | `create`, `get`, `list`, `update`, `remove` | Interface, vendor ID, product ID, serial number, endpoint, driver, timeout, reachable, enabled/disabled |
| Serial | `create`, `get`, `list`, `update`, `remove` | Port, baud rate, parity, data bits, stop bits, flow control, framing, timeouts, encoding, reachable, enabled/disabled |

Exact help:

```console
powerops help device usb create
powerops help device serial create
```

### Device Groups

| Command | Purpose |
|---|---|
| `device group create <name>` | Create a group with optional description, failure threshold, and enabled state. |
| `device group list` | List groups with filtering, sorting, offset, and limit. |
| `device group get <name>` | Read one group and its assignment view. |
| `device group update <name>` | Change name, description, failure threshold, or enabled state. |
| `device group remove <name>` | Remove a group; `--force` owns the documented assignment cleanup. |

Device Groups are monitored-sensor groupings. Actuator ordering and shutdown/startup behavior belong to Node Group assignments and orchestration links.

## Physical Nodes

Provider-qualified Physical Node types are:

```text
esxi  hyperv  linux  physical  proxmox  windows
```

Each type exposes the same command names, while capabilities depend on the selected provider and configuration:

| Command | Important arguments and options | Purpose |
|---|---|---|
| `list` | filters, availability, sorting, paging | List Nodes of the selected type. |
| `create <name> <connection-address>` | description, enabled state, wakeup delay, shutdown timeout, provider timeout, Authority port | Add a Node. |
| `get <name>` | `--health`, `--masterpassword` | Read one Node, optionally with health. |
| `update <name>` | `--name`, `--ip`, wakeup/shutdown/provider timing, Authority port | Update a Node. |
| `remove <name>` | `--force` | Remove a Node subject to live-reference restrictions. |
| `credentials <name>` | username, `--password` or `--password-env`, `--masterpassword` | Store encrypted credentials for a directly managed Node. |
| `attach <node-name> <device-name>` | `--role <role>` | Attach a Device to a Node. |
| `detach <node-name>` | `--role <role>` | Detach a Device assignment. |
| `health <node-name>` | `--network`, `--authority`, skip options, timeout, `--masterpassword` | Check selected health facets. |
| `poweron <node-name>` | `--masterpassword` | Start a supported Node and verify reachability. |
| `poweroff <node-name>` | `--masterpassword`, `--confirm-node-shutdown` | Shut down a supported Node. Authority-managed physical shutdown requires explicit confirmation. |
| `evacuate <source-node-name>` | `--target-node <name>`, `--mode live|cold`, `--poweroff-source`, `--masterpassword` | Migrate enabled Virtual Machine Nodes to an explicit target, then optionally power off a fully evacuated source. |

Example read commands:

```console
powerops node esxi list --available
powerops node proxmox get proxmox-01
powerops node linux health linux-01 --network
```

Power, evacuation, and provider-authenticated health commands can affect or access live infrastructure. Stop and verify the exact Node, provider path, Service mode, credential source, and recovery plan before execution.

## Virtual Machine Nodes

| Command | Important arguments and options | Purpose |
|---|---|---|
| `node vm list` | filter, Node, power/state, enabled state, sorting, paging | List Virtual Machine Nodes. |
| `node vm get <name>` | none | Read one Virtual Machine Node. |
| `node vm create <name> <vm-ref>` | `--node`, `--description`, `--os`, `--config` | Add a Virtual Machine Node record. |
| `node vm update <name>` | name, description, VM reference, Node, OS, configuration | Update the record. |
| `node vm remove <name>` | `--force` | Remove the record subject to reference restrictions. |
| `node vm discover` | `--node`, `--masterpassword` | Discover Virtual Machine Nodes through supported provider sessions. |
| `node vm health <name>` | `--masterpassword` | Read provider-backed health. |
| `node vm attach <vm-name> <device-name>` | `--role` | Attach a Device. |
| `node vm detach <vm-name>` | `--role` | Detach a Device assignment. |
| `node vm startup <name>` | `--masterpassword` | Start a supported Virtual Machine Node. |
| `node vm shutdown <name>` | `--masterpassword`, `--force` | Gracefully shut down or explicitly force power off. |
| `node vm suspend <name>` | `--masterpassword` | Suspend through a supported provider. |
| `node vm migrate <name>` | `--target-node <name>`, `--mode live|cold`, `--masterpassword` | Migrate to an explicit target Node. |

Do not treat `--force` as a general safety override. It selects forced Virtual Machine Node power behavior for the exact command.

## UPS Nodes

| Command | Purpose |
|---|---|
| `node ups create <name>` | Create a UPS Node with optional description, manufacturer, model, and enabled state. |
| `node ups list` | List UPS Nodes with filtering and paging. |
| `node ups get <name>` | Read one UPS Node. |
| `node ups update <name>` | Update name, description, manufacturer, model, or enabled state. |
| `node ups remove <name>` | Remove an unreferenced UPS Node. |
| `node ups attach <ups-name> <device-name>` | Attach a Device with optional role. |
| `node ups detach <ups-name>` | Detach a Device role. |
| `node ups poll <name>` | Poll current UPS state through the configured Device path. |

## Node Groups

| Command | Purpose |
|---|---|
| `node group create <name>` | Create a Node Group with optional description, failure threshold, and disabled state. |
| `node group list` | List groups with filtering, sorting, offset, and limit. |
| `node group get <name>` | Read one group and its assignments. |
| `node group update <name>` | Change name, description, failure threshold, or enabled state. |
| `node group assign <group-name> <node-name> --kind node|vm|ups` | Assign a resource and optionally define group shutdown/startup participation and order. |
| `node group unassign <node-name> --kind node|vm|ups` | Remove a resource from its current Node Group. |
| `node group remove <name>` | Remove a group; `--force` owns the documented assignment cleanup. |

Group shutdown and startup order is used when an orchestration policy controls the group.

## Outages

| Command | Important arguments and options | Purpose |
|---|---|---|
| `outage status` | none | Show the current active-outage summary. |
| `outage list` | status, active-only, date range, filter, sorting, paging | List visible outages. |
| `outage get <outage-key>` | none | Read one outage by its explicit key. |
| `outage create <notes>` | `--enable-automated-recovery`, `--affected-devices` | Open an outage and return its key. |
| `outage update <outage-key>` | notes, recovery flags, acknowledgement flags, status | Update the outage lifecycle. |
| `outage history` | `--days <count>` | Read outage history. |
| `outage remove <outage-key>` | `--force` | Hide an outage from normal views while preserving audit-relevant affected-Device history. |

Use the returned outage key for subsequent reads and changes. Do not guess or reuse an old key.

## Orchestration

| Command | Important arguments and options | Purpose |
|---|---|---|
| `orchestration create <name>` | `--description`, `--outage-prefix` | Create a stopped policy. |
| `orchestration list` | enabled/running filters, sorting, paging | List policies. |
| `orchestration get <name>` | none | Read one policy. |
| `orchestration update <name>` | name, description, outage prefix, enabled state | Update a stopped policy. |
| `orchestration remove <name>` | `--force` | Remove a policy. |
| `orchestration monitor-sensor <name> <sensor-name>` | none | Add a Device or Device Group sensor to a stopped policy. |
| `orchestration unmonitor-sensor <name> <sensor-name>` | none | Remove a monitored sensor from a stopped policy. |
| `orchestration control-actuator <name> <actuator-name>` | order, outage action, force/graceful settings, delays, evacuation target/mode, migrate-back choice | Add or update a Node or Node Group actuator link on a stopped policy. |
| `orchestration uncontrol-actuator <name> <actuator-name>` | none | Remove a controlled actuator from a stopped policy. |
| `orchestration plan <name>` | `--phase securing|recovering` | Preview expanded actions, ordering, targets, safety blockers, and recovery without executing actuators or changing outage state. |
| `orchestration freeze` | `--masterpassword` | Freeze automatic actuator shutdown and startup. |
| `orchestration unfreeze` | `--masterpassword` | Unfreeze automatic actuator work. |
| `orchestration start <name>` | none | Validate and mark a policy running for the background loop. |
| `orchestration stop <name>` | none | Stop background evaluation of the policy. |
| `orchestration evaluate` | `--masterpassword` | Evaluate enabled, running policies once. |
| `orchestration status [name]` | none | Show all policy status or one policy. |

For `control-actuator`, `--outage-action` accepts `shutdown`, `suspend`, or `evacuate`. Evacuation requires `--target-node` and `--migration-mode live|cold`; use `--migrate-back-on-recovery` or `--no-migrate-back-on-recovery` to make recovery behavior explicit.

Always run `orchestration plan` before starting or evaluating a policy that can control live resources. Confirm the expanded resource count, action order, exact targets, migration settings, shutdown behavior, freeze state, and recovery steps.

## Command discovery rule

When you need exact syntax:

```console
powerops help --all
powerops help <area>
powerops help <area> <type> <command>
```

Treat the installed help result as authoritative for that package version.
