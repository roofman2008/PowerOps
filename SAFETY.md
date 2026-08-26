# PowerOps Safety And Trust Guide

PowerOps can observe infrastructure, change operational state, call external providers, migrate workloads, and control power when the selected adapter supports those actions. Safety therefore depends on both the product boundary and disciplined human operation.

This guide describes current controls and operator responsibilities. It does not authorize a live action.

## The human-control boundary

A command, policy, saved configuration, environment value, automation schedule, or successful simulator run is not approval to affect live infrastructure.

Approval belongs at the point of action and must identify:

- the exact target;
- the requested action;
- whether the Service is `Real` or `Simulated`;
- the provider and credential path;
- the migration or shutdown mode;
- all active safety flags;
- expected impact and affected users;
- the backup and recovery path;
- the operator responsible for follow-through.

If any item is unknown, stop.

## Current product boundary

PowerOps currently uses a CLI connected to a TLS TCP Service. It does not ship:

- a browser control plane;
- an HTTP API;
- RBAC or MFA;
- a multi-user identity or approval workflow;
- an autonomous AI operator;
- universal support for every provider capability;
- real USB or serial command execution.

External identity, organizational approval, change tickets, separation of duties, provider-side roles, and physical access control remain the operator's responsibility.

## Simulator versus real mode

### Simulated mode

Simulated mode replaces real network, Authority, Node, and Device communication paths with manifest-backed sandbox behavior and uses a separate database. It is suitable for rehearsing:

- command syntax and response handling;
- inventory relationships;
- outage workflow;
- orchestration plans and ordering;
- expected securing and recovery sequences;
- selected deterministic failure scenarios.

Simulation does not prove live provider credentials, certificate trust, network reachability, workload compatibility, capacity, physical power recovery, or actual provider behavior.

### Real mode

Real mode can call configured live adapters. Before switching from simulation to real mode:

1. record the intended Service configuration;
2. stop and freeze policies;
3. restart the Service through the approved platform process;
4. verify the endpoint and certificate;
5. verify mode independently through the operational record;
6. begin with read-only inventory and health commands;
7. require a new approval for every consequential action.

Never infer Service mode from the command prompt, a resource name, or memory of the previous session.

## Action classes

### Read and observe

Examples include `help`, `list`, `get`, `status`, `plan`, license status, and most inventory views. These are the safest starting point, but they can still expose operational metadata. Protect their output.

### Change PowerOps state

Examples include creating or updating inventory, credentials, groups, outages, configuration, and orchestration policies. These changes may not immediately affect a provider, but they can change later automation behavior. Review them as operational changes.

### Call a live provider

Discovery, synchronization, health, Device polling, power operations, migration, evacuation, and orchestration evaluation can contact external systems. Provider permissions and side effects differ. Confirm capability and target before execution.

### Destructive or high-impact

Treat these as high impact:

- forced Virtual Machine Node shutdown;
- Physical Node shutdown;
- migration and evacuation;
- source shutdown after evacuation;
- automatic outage securing or recovery;
- database restore with existing-data clearing;
- forced removal that owns relationship cleanup;
- package purge and manual runtime-data deletion.

These require explicit human approval, an exact target, a backup, a recovery path, and post-action verification.

## Pre-action checklist

Before a live or destructive operation, answer all of these:

1. What exact command will run?
2. What exact resource name will it select?
3. What Service endpoint and TLS identity will receive it?
4. Is the Service mode confirmed?
5. Which Authority or Node provider session will perform the work?
6. Does that provider advertise and actually support the capability?
7. Where do credentials come from, and are they least-privileged?
8. What users, workloads, Devices, Nodes, or groups can be affected?
9. Is the current database backed up to a protected path?
10. Is out-of-band access available if PowerOps or the network is unavailable?
11. What is the stop condition?
12. What is the recovery action, and who owns it?
13. Has an authorized human approved this exact action now?

Record answers without recording secret values.

## Target and mode visibility

Use explicit names and options. Avoid commands assembled from ambiguous shell variables or copied from a different environment.

Before migration or evacuation, display:

- current source placement;
- target Node identity and provider;
- `live` or `cold` mode;
- whether source power-off is requested;
- whether migration back on recovery is requested;
- all expanded resources in an orchestration plan.

Before a power command, display:

- Physical Node or Virtual Machine Node name;
- provider and Authority relationship;
- current power and health state;
- dependent workloads;
- Wake-on-LAN or out-of-band recovery readiness;
- graceful versus forced behavior.

Do not use similar names as confirmation. Read the selected resource.

## Orchestration safety

Orchestration can turn one sensor observation into actions across multiple expanded resources.

Required practice:

- keep new or changed policies stopped;
- freeze automation during review;
- inspect the policy, sensors, actuators, group assignments, and both plan phases;
- verify `orchestrator.maxAutomaticResourceCount` and other automatic-control settings;
- confirm the Service runtime master password is available without printing it;
- start only after approval;
- monitor status, outage state, resource health, and orchestration logs;
- stop the policy when behavior is unexpected;
- remember that stopping or freezing does not reverse completed work and may not interrupt a provider call already in progress.

Overlapping policies can contend for the same expanded live resource. Do not intentionally rely on conflict handling as a substitute for clear policy ownership.

## Secrets and privacy

### Secret types

Protect:

- TLS PFX passwords;
- orchestration master passwords;
- provider passwords, API secrets, and private keys;
- license files and trial state;
- certificate private keys;
- database backups;
- private hostnames, IP addresses, account names, and topology details;
- logs and audit records that reveal operational context.

### Safe input

- use masked interactive prompts for human entry;
- use environment-variable-name options for unattended entry;
- scope environment values to the intended process or Service;
- keep Linux Service environment data root-owned with mode `0600`;
- use an approved Windows Service or secret-management process;
- remove temporary process environment values after use;
- rotate secrets through a reviewed procedure.

### Do not

- put secret values in command arguments;
- store them in JSON configuration;
- paste them into documentation, tickets, chat, or screenshots;
- print complete Service environment data;
- print PFX contents or private-key output;
- place private license-signing keys on the PowerOps host;
- assume redaction makes every log or backup safe to publish.

## Encryption at rest

Sensitive stored configuration and credentials can be encrypted when encryption is enabled. Encryption requires correct master-password ownership and does not protect data already copied into another system.

Encryption is not a substitute for:

- operating-system permissions;
- database and backup access control;
- secure environment handling;
- provider-side least privilege;
- TLS transport;
- log review;
- incident response.

Do not disable encryption to work around an authorization or credential problem.

## TLS and certificate trust

PowerOps requires TLS between CLI and Service.

The Service must have a valid PFX and matching runtime password. The CLI should use:

- normal operating-system trust;
- the certificate host name through `TargetHost`;
- an optional exact SHA-256 leaf pin when operationally justified.

A pin mismatch can indicate an expected certificate rotation, the wrong Service, a regenerated local certificate, or a security problem. Verify the endpoint and authorization before changing the pin.

Do not weaken certificate validation merely to make a connection succeed. Resolve host-name, chain, expiry, private-key, password, and pin problems by cause.

## Logs, audit, and accountability

Use Service and orchestration logs to understand what PowerOps observed and attempted. Preserve timestamps, command area, safe resource names, response status, and recovery result.

Do not claim success from a command exit alone when the operation has external effects. Verify the provider state and PowerOps state afterward.

For a significant action, record:

- who approved it;
- who executed it;
- exact target and mode;
- planned effect;
- start and end time;
- returned status;
- independent post-action state;
- failures or partial results;
- recovery work and owner.

Redact material that is not needed for accountability.

## Backup and recovery

Before a risky change:

- create a PowerOps database backup;
- verify the backup path and access permissions;
- preserve current certificate, license, and essential configuration information;
- confirm provider-native or workload-native recovery where applicable;
- verify out-of-band access.

Database restore changes PowerOps state; it does not undo external provider actions. A restored placement record cannot move a workload back by itself, and a restored power-state record cannot turn a machine on.

After failure or partial completion, reconcile PowerOps data with the real provider before retrying automation.

## Failure behavior

When an action partially succeeds:

1. stop issuing new commands to the same targets;
2. freeze and stop relevant policies when safe to do so;
3. preserve logs and current status without secrets;
4. read actual provider and PowerOps state;
5. identify completed, failed, and unknown steps;
6. choose one recovery owner;
7. recover through the least harmful supported path;
8. update outage and operational records truthfully.

Do not hide partial results behind a generic success statement.

## Ethical work principles

The following Quranic principles can guide responsible infrastructure work:

- **Amanah, trust (4:58):** treat systems, credentials, access, data, and operator authority as things entrusted to your care.
- **Tabayyun, verification (49:6):** verify a report, target, mode, and failure before acting where harm may follow.
- **Sidq, truthful speech (33:70):** state what happened clearly; separate success, failure, uncertainty, and unverified belief.
- **Privacy (49:12; 24:27):** avoid unnecessary exposure, inspection, and access; collect and share only what the task needs.
- **Mizan, balance (55:7-9):** balance automation with human control, speed with safety, and recovery urgency with disciplined verification.
- **Accountability (99:7-8; 17:36):** treat commands, approvals, access, and claims as consequential and traceable.

These are work applications, not tafsir, religious rulings, or substitutes for technical evidence and operator judgment. No Arabic text or translation is quoted here.

## Escalation boundary

Escalate instead of continuing when:

- identity or certificate trust is uncertain;
- a real target differs from the reviewed plan;
- a provider capability is missing or inconsistent;
- credentials may be compromised;
- a backup cannot be created or restored safely;
- an action is partial and actual state is unclear;
- multiple operators or policies may control the same resource;
- recovery requires physical intervention or provider actions outside PowerOps;
- legal, contractual, safety, or organizational approval is missing.

For diagnosis, continue with [Troubleshooting](TROUBLESHOOTING.md). For commands, use [Commands](COMMANDS.md).
