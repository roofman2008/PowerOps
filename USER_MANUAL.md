# PowerOps User Manual

This manual covers normal PowerOps use on Windows and Linux after the Service and CLI are installed. For installation, start with [Windows](WINDOWS.md) or [Linux](LINUX.md). For every available command family, see [Commands](COMMANDS.md).

## 1. How PowerOps works

You enter commands through the `powerops` CLI. The CLI connects to the PowerOps Service using TLS. The Service validates the command, authorization, license, current state, and selected provider capability before returning a structured result.

The Service can start in one of two modes:

- `Real`: uses configured live infrastructure adapters;
- `Simulated`: uses the manifest-backed sandbox and a separate database.

Command names are the same in both modes. Always know which mode the Service is using before an operation that can affect infrastructure.

## 2. Main concepts

| Concept | Meaning |
|---|---|
| Authority | A provider or control-plane endpoint, such as vCenter, Azure, AWS, or Linode. It owns authentication, observed identity, capabilities, and provider inventory. |
| Device | A monitored or assigned endpoint. Current types are network, HTTP, SSH, USB, and serial. |
| Physical Node | A managed compute host or machine, qualified by provider type such as ESXi, Hyper-V, Linux, Proxmox, or Windows. |
| Virtual Machine Node | A managed virtualized workload linked to a provider or Physical Node. |
| UPS Node | A managed UPS record linked to a Device path. |
| Device Group | A group of Device sensors with a failure threshold. |
| Node Group | A group of Physical Nodes, Virtual Machine Nodes, or UPS Nodes with assignment-level shutdown/startup participation and order. |
| Outage | A power or availability incident with an explicit key and lifecycle. |
| Orchestration policy | A policy that monitors Device or Device Group sensors and controls Node or Node Group actuators. |

Names are the normal selectors for managed resources. Use the exact returned name; do not substitute database IDs.

## 3. First session

Verify the Service and entitlement:

```console
powerops help
powerops license status
```

Read the current inventory and policy state:

```console
powerops device network list
powerops node esxi list
powerops node vm list
powerops outage status
powerops orchestration status
```

On a new installation, some lists may be empty. In simulated mode, the selected manifest normally supplies sandbox inventory.

If `powerops help` cannot connect, stop here and use [Troubleshooting](TROUBLESHOOTING.md#the-cli-cannot-connect-to-the-service).

## 4. Help, completion, REPL, output, and language

### Help

```console
powerops help
powerops help --all
powerops help workflows
powerops help examples
powerops help authority
powerops help device network scan
powerops help orchestration control-actuator --outage-action
```

Exact command help shows required arguments, options, accepted values, examples, related configuration, and the returned shape.

### Completion

Windows PowerShell:

```powershell
New-Item -ItemType File -Force -Path $PROFILE
powerops completion script powershell | Add-Content -Path $PROFILE
. $PROFILE
```

Bash:

```bash
powerops completion script bash >> ~/.bashrc
source ~/.bashrc
```

Zsh:

```bash
powerops completion script zsh >> ~/.zshrc
source ~/.zshrc
```

Completion suggests catalog entries and selected resource names. Selecting a completion does not itself execute the completed operational command.

### Interactive prompt

```console
powerops repl
```

The REPL uses the same Service, TLS, authorization, and command behavior as one-shot CLI commands. Use it for interactive exploration, not as a safety bypass.

### Output

```console
powerops node vm list --output human
powerops node vm list --output table
powerops node vm list --output json
powerops node vm list --json
```

Use JSON for automation or structured capture. Sensitive values remain redacted. `--format` is unsupported.

### Language

```console
powerops --culture en help
powerops --culture fr-FR help
powerops --culture de-DE help
```

Culture changes human text. Command syntax and JSON remain invariant.

## 5. License workflow

### Check status

```console
powerops license status
```

### Start a local trial

Installers normally start the local trial. If an authorized installation requires it:

```console
powerops license start-trial
powerops license status
```

The trial is machine-bound and cannot be reset by rerunning the command after expiry.

### Request and install a signed license

1. Generate the hashed fingerprint:

   ```console
   powerops license fingerprint --output json
   ```

2. Transfer only the required fingerprint result through the approved licensing channel.
3. Receive the signed license file.
4. Store it in a protected local path.
5. Install and verify:

   ```console
   powerops license set --file <license-file-path>
   powerops license status
   ```

The fingerprint does not return raw hardware identifiers. Do not edit the signed license file.

## 6. A safe change workflow

Use this sequence for inventory, configuration, or policy changes:

1. Read current state with `list`, `get`, `status`, `health`, or `plan`.
2. Capture the exact target names.
3. Back up the database before a risky or broad change.
4. Rehearse the command in simulation when practical.
5. Apply one bounded change.
6. Read the changed resource again.
7. Check related health, outage state, policy status, and logs.
8. Record the result and recovery action.

Do not combine discovery, credential rotation, migration, power control, and policy activation into one unreviewed session.

## 7. Authority workflows

Supported Authority qualifiers are `vcenter`, `azure`, `aws`, and `linode`.

### Register an Authority

Provider fields and authentication modes differ. Read exact help first:

```console
powerops help authority vcenter create
powerops help authority azure create
powerops help authority aws create
powerops help authority linode create
```

Example vCenter registration:

```console
powerops authority vcenter create office-vcenter --endpoint <vcenter-url> --auth UsernamePassword --description "Primary virtualization control plane"
```

Do not use `--skip-tls-validation` unless the endpoint is an explicitly trusted isolated lab and the risk is accepted.

### Store credentials

Interactive masked entry:

```console
powerops authority vcenter credentials office-vcenter --principal <account-name> --secret --masterpassword
```

Unattended entry by environment-variable name:

```console
powerops authority vcenter credentials office-vcenter --principal <account-name> --secret-env <secret-env-name> --masterpassword-env <master-password-env-name>
```

The Service returns credential-presence status, not the stored secret.

### Probe identity and capabilities

```console
powerops authority vcenter probe office-vcenter --masterpassword
powerops authority vcenter get office-vcenter
```

Probe before trusting discovery or synchronization. If the observed provider identity changed, investigate first. `rebind` is an explicit acceptance action for a verified new identity and is blocked while managed resources reference the Authority.

### Discover without persisting

```console
powerops authority vcenter discover office-vcenter --resources all --masterpassword
```

Review names, provider references, placement, and capability output.

### Synchronize inventory

```console
powerops authority vcenter sync office-vcenter --resources all --masterpassword
```

Synchronization upserts observed resources and reports missing resources. It does not silently delete missing inventory.

### Update or remove

```console
powerops authority vcenter update office-vcenter --description "Primary virtualization control plane"
powerops authority vcenter remove retired-vcenter
```

Removal is blocked while a Physical Node or Virtual Machine Node references the Authority.

## 8. Device inventory

### Discover network Devices

Find the exact local interface name using your operating system, then scan the usable IPv4 prefixes owned by that interface:

```console
powerops device network scan --interface <interface-name>
```

Review results before updating inventory:

```console
powerops device network scan --interface <interface-name> --update-inventory
powerops device network list --output table
```

The scan is interface-local. It does not accept a positional CIDR and does not traverse routed downstream networks that the interface does not own.

### Add or update a network Device

```console
powerops device network create core-switch <ip-address> <mac-address> --type Switch --description "Core switch"
powerops device network get core-switch
powerops device network update core-switch --hostname <host-name> --vendor <vendor-name> --wol
```

Only set `--wol` when the target and network path genuinely support Wake-on-LAN.

### Monitor reachability

```console
powerops device network monitor
powerops device network list --online-only
powerops device network list --offline-only
```

Monitoring updates reachability observations. Investigate topology, power, and transport before treating one unreachable result as proof of device failure.

### HTTP Device definitions

```console
powerops device http create ups-api <base-url> --method GET --auth-config-key <protected-config-key>
powerops device http get ups-api
powerops device http list --enabled
```

Use configuration references for protected authentication material. `--allow-invalid-tls` weakens trust and should be limited to an accepted lab case.

### SSH Device definitions

```console
powerops device ssh create appliance-shell --hostname <host-name> --port 22 --username <account-name> --auth-config-key <protected-config-key>
powerops device ssh get appliance-shell
```

Reference protected password or key material. Do not place private keys or passwords in command arguments.

### USB and serial definitions

```console
powerops device usb create rack-usb --vendor-id <vendor-id> --product-id <product-id> --serial-number <serial-number>
powerops device serial create ups-serial <port-name> --baud-rate <baud-rate> --parity <parity>
```

These commands manage inventory definitions. Real USB and serial command execution is not currently available.

### Remove a Device

Read assignments and outage history before removal:

```console
powerops device network get core-switch
powerops device network remove core-switch
```

`--force` bypasses confirmation only. It does not detach a Node or erase outage-history references.

## 9. Device Groups

Create a sensor group:

```console
powerops device group create critical-network --description "Critical network sensors" --failure-threshold 2
powerops device group list
powerops device group get critical-network
```

Update health settings:

```console
powerops device group update critical-network --failure-threshold 1 --enabled
```

Device Groups are monitoring groups. Shutdown/startup ordering belongs to Node Group assignments and orchestration actuator links.

Forced group removal owns the documented assignment cleanup. Review the group first:

```console
powerops device group get critical-network
```

Then use `device group remove <name> --force` only after verifying the exact group and intended cleanup.

## 10. Physical Node inventory

Provider qualifiers are `esxi`, `hyperv`, `linux`, `physical`, `proxmox`, and `windows`.

### Create and inspect a Node

```console
powerops node esxi create esxi-01 <connection-address> --description "Primary host"
powerops node esxi get esxi-01
powerops node esxi list --available --output table
```

Use the qualifier that represents the provider path. A cataloged command still depends on the selected provider supporting the operation.

### Store directly managed Node credentials

```console
powerops node esxi credentials esxi-01 --username <account-name> --password --masterpassword
```

For unattended use:

```console
powerops node esxi credentials esxi-01 --username <account-name> --password-env <password-env-name> --masterpassword-env <master-password-env-name>
```

### Check health

```console
powerops node esxi health esxi-01 --network
powerops node esxi health esxi-01 --authority --masterpassword
powerops node esxi health esxi-01 --network --authority --masterpassword
```

Use `--timeout` only after understanding the provider and network latency. A longer timeout can delay an operator session without repairing the underlying path.

## 11. Virtual Machine Nodes

### Create and list records

```console
powerops node vm create app-01 <provider-vm-reference> --node esxi-01 --os <operating-system>
powerops node vm get app-01
powerops node vm list --node esxi-01 --output table
```

### Discover through a Node

```console
powerops node vm discover --node esxi-01 --masterpassword
```

Review the returned provider references and placement before changing inventory.

### Check health

```console
powerops node vm health app-01 --masterpassword
```

### Power operations

The following templates can affect a live Virtual Machine Node. Do not run them until you have verified the Service mode, exact VM name, provider path, dependent services, backup state, and recovery access.

```console
powerops node vm startup <vm-name> --masterpassword
powerops node vm shutdown <vm-name> --masterpassword
powerops node vm suspend <vm-name> --masterpassword
```

`node vm shutdown --force` selects forced power-off behavior. Use it only when graceful shutdown has been reviewed and is not acceptable or has failed under an approved recovery procedure.

## 12. UPS Nodes

Create a UPS Node and attach its Device path:

```console
powerops node ups create rack-ups --manufacturer <manufacturer> --model <model>
powerops node ups attach rack-ups <device-name> --role primary
powerops node ups poll rack-ups
powerops node ups get rack-ups
```

Polling records the state available from the configured Device path. Confirm that the Device definition matches the real UPS interface before relying on the result.

## 13. Device assignment and reachability

Attach a Device to a Physical Node:

```console
powerops node esxi attach esxi-01 core-switch --role management
powerops node esxi get esxi-01
```

Attach a Device to a Virtual Machine Node:

```console
powerops node vm attach app-01 app-network --role primary
powerops node vm get app-01
```

Detach by role when multiple assignments are possible:

```console
powerops node esxi detach esxi-01 --role management
powerops node vm detach app-01 --role primary
```

Reachability is an observation, not a complete health diagnosis. Combine Device monitoring, Node network health, provider health, current power state, and logs before deciding that a target has failed.

## 14. Node Groups

Create a group:

```console
powerops node group create application-stack --description "Application stack"
```

Assign resources with explicit kind and order:

```console
powerops node group assign application-stack app-01 --kind vm --group-shutdown-order 1 --group-startup-order 1
powerops node group assign application-stack esxi-01 --kind node --group-shutdown-order 2 --group-startup-order 2
powerops node group get application-stack
```

You can explicitly disable group participation for an assignment with `--no-group-shutdown` or `--no-group-startup`.

Unassign by resource name and kind:

```console
powerops node group unassign app-01 --kind vm
```

Review every assignment before using the group as an orchestration actuator. Shutdown and recovery apply ordered, expanded resources rather than treating the group as one opaque target.

## 15. Master password and credentials

The orchestration master password protects sensitive configuration and stored provider credentials. It is separate from the TLS PFX password and provider passwords.

Interactive protected command:

```console
powerops config enable-encryption --masterpassword
```

Unattended protected command:

```console
powerops config get <protected-key> --masterpassword-env <master-password-env-name>
```

Rules:

- use masked prompts for normal human operation;
- pass environment-variable names for unattended operation;
- never put secret values directly in arguments;
- do not print environment values during troubleshooting;
- keep Service runtime secrets scoped to the Service process or approved secret store;
- rotate secrets as a planned change with backup and recovery steps;
- preserve the master password needed to decrypt current protected values.

If master-password validation fails, stop repeated attempts and verify which environment or prompt is supplying the value. Do not disable encryption to bypass a credential problem.

## 16. Virtual Machine Node migration

Migration requires an explicit target and mode:

```text
powerops node vm migrate <vm-name> --target-node <target-node> --mode live|cold --masterpassword
```

Before running it:

1. verify the source placement with `node vm get`;
2. verify source and target Node health;
3. confirm the provider supports the selected migration mode;
4. confirm storage, networking, compatibility, capacity, and maintenance constraints outside PowerOps;
5. preserve a current database backup;
6. verify the exact VM and target names;
7. obtain explicit human approval.

Only after those checks should an operator enter the real command. Afterward, read the Virtual Machine Node again and confirm provider placement and health.

## 17. Physical Node evacuation

Evacuation migrates enabled Virtual Machine Nodes from one source to one explicit target:

```text
powerops node <provider> evacuate <source-node> --target-node <target-node> --mode live|cold --masterpassword
```

`--poweroff-source` requests source shutdown only after all migrations succeed. It materially increases impact.

Before evacuation:

1. list every Virtual Machine Node on the source;
2. verify the target is not the source and has sufficient external capacity;
3. verify all required provider capabilities and credentials;
4. confirm the migration mode for every workload;
5. confirm what happens if one migration fails;
6. preserve a database backup and external provider recovery path;
7. obtain explicit approval for the exact source, target, mode, and power-off choice.

After evacuation, verify each placement. Do not assume source shutdown occurred unless the result and provider state confirm it.

## 18. Outage lifecycle

The normal lifecycle is:

```text
Detected -> Confirmed -> Securing -> Secured -> Recovering -> Resolved
```

Alternative states include `FalseAlarm` and `SecuringFailed`.

### Open an outage

```console
powerops outage create "Rack power warning" --affected-devices core-switch,rack-ups
```

Capture the returned outage key.

### Read and acknowledge

```console
powerops outage get <outage-key>
powerops outage update <outage-key> --is-acknowledged
powerops outage status
```

### Update notes or recovery policy

```console
powerops outage update <outage-key> --notes "Utility power confirmed unavailable"
powerops outage update <outage-key> --enable-automated-recovery
```

Enabling automated recovery is an operational decision. Confirm the associated policy, sensors, actuators, runtime authorization, and recovery ordering first.

### Resolve or classify

Use exact help for allowed status values and valid transitions:

```console
powerops help outage update --status
powerops outage update <outage-key> --status resolved
```

### History and removal

```console
powerops outage history --days 30
powerops outage list --active-only
```

`outage remove` hides the outage from normal views but preserves affected-Device history used for audit and reference protection. Use `--force` only after confirming the exact outage key.

## 19. Orchestration policies

Orchestration monitors Device or Device Group sensors and controls Physical Node, Virtual Machine Node, UPS Node, or Node Group actuators according to the configured links and safety settings.

### Create a stopped policy

```console
powerops orchestration create rack-policy --description "Rack outage policy" --outage-prefix RACK
```

### Add sensors

```console
powerops orchestration monitor-sensor rack-policy critical-network
```

Sensors can be Devices or Device Groups. Review failure thresholds and current reachability before starting the policy.

### Add a shutdown actuator

```console
powerops orchestration control-actuator rack-policy application-stack --order 1 --outage-action shutdown --no-force-shutdown --graceful-shutdown-timeout 300000 --shutdown-delay 30000 --startup-delay 30000
```

This changes policy state but does not immediately execute the actuator while the policy is stopped. Review the resulting policy.

### Add an evacuation actuator

Template only:

```text
powerops orchestration control-actuator <policy> <source-node-or-group> --outage-action evacuate --target-node <target-node> --migration-mode live|cold --migrate-back-on-recovery
```

Do not add or activate this link until source expansion, target capacity, provider capability, recovery placement, and failure behavior are reviewed.

### Preview the plan

```console
powerops orchestration plan rack-policy --phase securing
powerops orchestration plan rack-policy --phase recovering
```

Plan previews expanded resources, order, actions, targets, recovery choices, and safety blockers without executing actuators or writing outage state. Treat the plan as necessary review evidence, not a guarantee that live provider calls will succeed.

### Freeze and unfreeze automation

```console
powerops orchestration freeze --masterpassword
powerops orchestration status
```

Freeze blocks automatic actuator shutdown and startup. It does not undo actions already completed and does not necessarily interrupt a provider call already in progress.

Unfreeze only after reviewing current sensors, outages, policies, and plans:

```console
powerops orchestration unfreeze --masterpassword
```

### Start a policy

Starting enables the background loop for the policy:

```text
powerops orchestration start <policy-name>
```

Before running it:

1. keep the Service frozen while reviewing;
2. inspect `orchestration get` and both plan phases;
3. verify every monitored sensor and controlled resource;
4. confirm automatic shutdown/startup settings and resource limits;
5. confirm `POWEROPS_ORCHESTRATION_MASTER_PASSWORD` is available to the Service without printing it;
6. verify backup, out-of-band access, and recovery ownership;
7. obtain explicit approval.

### Evaluate once

```text
powerops orchestration evaluate --masterpassword
```

This evaluates enabled, running policies once and can cause live actuator work when conditions and configuration permit. Use the same approval boundary as policy start.

### Monitor and stop

```console
powerops orchestration status rack-policy
powerops orchestration get rack-policy
powerops logs follow --source orchestration --tail 50
powerops orchestration stop rack-policy
```

Stopping prevents later background evaluations. It does not reverse completed actions. If recovery is incomplete, keep ownership with an operator until target state and outage state are verified.

### Edit a policy

Stop the policy before changing sensors or actuators:

```console
powerops orchestration stop rack-policy
powerops orchestration unmonitor-sensor rack-policy critical-network
powerops orchestration uncontrol-actuator rack-policy application-stack
powerops orchestration update rack-policy --description "Revised rack policy"
```

Then rebuild both plans and repeat the approval process.

## 20. Database backup and restore

### Back up

Windows example:

```powershell
powerops database backup --path "C:\secure\powerops-backups\powerops-backup.json"
```

Linux example:

```bash
powerops database backup --path /secure/powerops-backups/powerops-backup.json
```

Protect backups because they contain operational inventory and configuration representations, even though protected values are not exposed as clear-text credentials.

### Restore

Restore changes persistent state. Stop and verify the selected file, intended target Service, current backup, and concurrent activity first.

Template:

```text
powerops database restore <backup-path> --clear-existing
```

Recommended procedure:

1. freeze and stop orchestration policies;
2. create and preserve a new backup of the current state;
3. verify the restore file origin, date, scope, and permissions;
4. stop concurrent operator changes;
5. obtain explicit restore approval;
6. run restore once;
7. inspect license, configuration, inventory, assignments, outage state, and policies;
8. run read-only health and status commands;
9. unfreeze or restart policies only after review.

## 21. Logs and health diagnostics

### Follow logs

```console
powerops logs follow
powerops logs follow --source service --tail 50
powerops logs follow --source orchestration --tail 50
powerops logs follow --source all --output json
```

Do not paste unreviewed logs into tickets or chat. Remove private hostnames, addresses, account names, paths, and operational details that are not required for diagnosis.

### Health commands

```console
powerops device network monitor
powerops node esxi health esxi-01 --network
powerops node esxi health esxi-01 --authority --masterpassword
powerops node vm health app-01 --masterpassword
powerops node ups poll rack-ups
powerops outage status
powerops orchestration status
```

One successful probe is not proof that every provider operation is safe. One failed probe is not proof that the target is destroyed. Correlate network, provider, power, outage, and log evidence.

## 22. Simulator-first operation

The simulator is selected in Service startup configuration and uses a separate SQLite database. See [Configuration](CONFIGURATION.md#simulation).

Use it to rehearse:

- inventory reads and updates;
- Authority discovery and synchronization flow;
- Device monitoring;
- Node and Virtual Machine Node health and power command shapes;
- migration and evacuation decision flow;
- outage progression;
- orchestration plan, securing, and recovery behavior;
- failure scenarios supplied by the selected manifest.

Recommended rehearsal:

1. set `Simulation:Mode` to `Simulated`;
2. select a known manifest and scenario;
3. restart the Service;
4. verify mode through your operational configuration record;
5. run read-only inventory and status commands;
6. build the intended policy in the simulator;
7. inspect securing and recovering plans;
8. run only the approved simulated actions;
9. record expected targets and results;
10. switch to `Real` only through a separate reviewed restart.

Simulation cannot prove live provider credentials, compatibility, capacity, network behavior, or physical recovery. It improves preparation without replacing live readiness checks.

## 23. Daily operator checklist

At the start of a shift or maintenance window:

- confirm Service mode and endpoint;
- run `license status`;
- review `outage status`;
- review `orchestration status` and freeze state;
- check monitored Device reachability;
- inspect relevant Node and Virtual Machine Node health;
- confirm recent backup availability;
- review recent Service and orchestration logs;
- identify who owns approval and recovery for planned actions.

At the end:

- stop any temporary policy;
- confirm no unexpected active outage remains;
- confirm controlled resources reached the intended state;
- preserve required logs and backup references without secrets;
- record unresolved failures and the responsible operator.

## 24. When to stop

Stop and investigate when:

- the CLI connects to an unexpected endpoint or certificate;
- the Service mode is unclear;
- an Authority identity changed unexpectedly;
- a target name, placement, or provider path is ambiguous;
- health and provider state disagree;
- a plan expands to unexpected resources;
- required credentials or master-password ownership is unclear;
- the current database cannot be backed up;
- a recovery path or out-of-band access is unavailable;
- another operator or policy may control the same resource;
- logs show unredacted sensitive data;
- a migration, evacuation, power, restore, or recovery result is partial.

Use the [Safety guide](SAFETY.md) for the decision boundary and [Troubleshooting](TROUBLESHOOTING.md) for diagnosis.
