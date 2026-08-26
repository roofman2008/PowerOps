# PowerOps Troubleshooting

Start with the symptom, gather the minimum safe information, and avoid changing several variables at once. Never print passwords, Service environment values, private keys, complete PFX output, license contents, or unredacted backups.

## Quick triage

1. Confirm the intended machine and Service endpoint.
2. Check whether the PowerOps Service is running.
3. Run `powerops help`.
4. Run `powerops license status` if the CLI connects.
5. Note the exact safe error category and time.
6. Check recent Service logs.
7. Verify configuration paths and presence of required files without printing secret contents.
8. Make one bounded correction, restart only when required, and retry a read-only command.

## The CLI cannot connect to the Service

### Symptoms

- connection refused;
- connection timeout;
- Service unavailable guidance;
- the CLI reaches the wrong host or port;
- the Service is listening but TLS negotiation fails.

### Windows checks

```powershell
Get-Service -Name PowerOps
Get-NetTCPConnection -State Listen | Where-Object LocalPort -eq 5000
```

Check installed CLI settings in the selected installation root, normally:

```text
C:\Program Files\PowerOps\cli\appsettings.json
```

Verify `TcpServer:Host`, `TcpServer:Port`, `TcpClient:Tls:TargetHost`, and optional `PinnedCertificateSha256` without exposing unrelated configuration.

### Linux checks

```bash
systemctl status powerops --no-pager
ss -ltn | grep ':5000 '
```

Check:

```text
/opt/powerops/cli/appsettings.json
```

### Corrective sequence

1. Start the Service if it is stopped and the TLS requirements are satisfied.
2. Confirm that CLI host and port match the Service listener.
3. Confirm no other process owns the configured port.
4. Confirm local firewall or network policy permits the intended path.
5. Resolve any TLS-specific error below.
6. Retry `powerops help`.

Do not expose the Service beyond the local machine until certificate trust, network access control, and operational ownership are configured for shared access.

## Connection timeout

The CLI reports its configured `TcpClient:TimeoutMs` for controlled timeout failures.

First decide whether the Service is unreachable or the selected operation is legitimately long-running. Check Service health and logs. For an approved long local operation, use a process-scoped override.

Windows PowerShell:

```powershell
$env:TcpClient__TimeoutMs = "120000"
powerops help
Remove-Item Env:TcpClient__TimeoutMs
```

Linux:

```bash
export TcpClient__TimeoutMs="120000"
powerops help
unset TcpClient__TimeoutMs
```

Raising a timeout does not fix a stopped Service, incorrect endpoint, deadlock, network block, or provider failure.

## TLS certificate problems

### Certificate pin mismatch

Possible causes:

- local TLS was regenerated;
- a production certificate was rotated;
- the CLI points to a different Service;
- the endpoint is being intercepted or misdirected.

Do not immediately replace the pin. Verify the Service machine, endpoint, certificate change record, and expected SHA-256 fingerprint through a trusted channel. Update the pin only after the new certificate is authorized.

### Untrusted certificate

The certificate chain is not trusted by the CLI machine.

- For a production certificate, install the required trusted issuing chain through the operating system.
- For a local generated certificate, use the installed CLI configuration created by local setup.
- Do not disable validation to hide the error.

### Certificate name or target-host mismatch

`TcpClient:Tls:TargetHost` must match a name covered by the Service certificate. Confirm how the operator reaches the Service and update either the certificate or the intended target host. Do not use an unrelated host name merely because it connects.

### PFX password error

The Service cannot open the PFX with the runtime value named by `TcpServer:Tls:CertificatePasswordEnvironmentVariable`.

Check only presence and ownership:

- the configured environment-variable name is correct;
- the Service process receives a non-empty value;
- the selected PFX is the one paired with that value;
- the Service was restarted after a secret change.

Do not print the password.

### Missing private key

The Service PFX must contain the certificate and private key. Replace it with a correctly exported PFX from the authorized certificate owner. A public certificate alone is insufficient.

### Expired or not-yet-valid certificate

Check system time and certificate validity. Replace or renew the certificate through the approved certificate lifecycle, update trust or pins as required, restart the Service, and verify `powerops help`.

## The Service is not running on Windows

Check state:

```powershell
Get-Service -Name PowerOps
```

Start from an elevated PowerShell window:

```powershell
Start-Service -Name PowerOps
```

If it stops again, inspect:

- Windows Event Viewer;
- `C:\ProgramData\PowerOps\logs`;
- `C:\ProgramData\PowerOps\config\appsettings.Production.json`;
- presence and permissions of `C:\ProgramData\PowerOps\config\tls\powerops-service.pfx`;
- presence, not value, of required PowerOps Service environment entries;
- database path and directory permissions;
- port ownership.

After correcting one cause:

```powershell
Restart-Service -Name PowerOps
powerops help
```

For generated local TLS that is missing or corrupted, preserve runtime data, remove the existing installation through Windows Apps and Features, and reinstall the trusted MSI to recreate local TLS. Review retained ProgramData before replacement and do not delete the database or license state unless intentionally approved.

## The Service is not running on Linux

Check status and recent journal entries:

```bash
systemctl status powerops --no-pager
journalctl -u powerops.service -n 120 --no-pager
```

Check required files and key presence without printing values:

```bash
sudo ls -l /etc/powerops/appsettings.Production.json /etc/powerops/powerops.env /etc/powerops/tls/powerops-service.pfx
sudo awk -F= '/^[A-Za-z_][A-Za-z0-9_]*=/ { print $1 " present" }' /etc/powerops/powerops.env
```

Common causes:

- missing PFX;
- missing `POWEROPS_TLS_CERTIFICATE_PASSWORD`;
- PFX/password mismatch;
- PFX lacks a private key;
- invalid JSON;
- unavailable database directory;
- configured port already in use;
- incorrect permissions.

After correcting one cause:

```bash
sudo systemctl restart powerops
systemctl status powerops --no-pager
powerops help
```

For authorized generated local TLS repair, follow the [Linux repair procedure](LINUX.md#repair-generated-local-tls) from the trusted extracted package directory. It rotates the local PFX, matching password, and CLI pin. Investigate unexplained certificate changes before repair.

## A required runtime environment value is missing

Common runtime names:

- `POWEROPS_TLS_CERTIFICATE_PASSWORD`;
- `POWEROPS_ORCHESTRATION_MASTER_PASSWORD`.

Check whether the key is present, not what it contains.

On Linux, list only key names:

```bash
sudo awk -F= '/^[A-Za-z_][A-Za-z0-9_]*=/ { print $1 " present" }' /etc/powerops/powerops.env
```

On Windows, use your approved Service-management interface to verify that the PowerOps Service has the required entry. Do not dump the complete Service registry environment or machine environment into a terminal or support bundle.

After an authorized update, restart the Service. A terminal environment change does not automatically update an already running Service process.

## Master-password authorization fails

### Interactive use

Use bare `--masterpassword` and enter the value at the masked prompt:

```console
powerops config get <protected-key> --masterpassword
```

### Unattended use

Pass the environment-variable name:

```console
powerops config get <protected-key> --masterpassword-env <master-password-env-name>
```

Check:

- only one master-password input method is supplied;
- the environment variable exists in the CLI process;
- the stored encryption state was created with the expected password;
- the Service runtime password and interactive operator password have not drifted during rotation.

Do not repeatedly guess, print the value, or disable encryption. Escalate to the owner of the current encrypted state.

## Trial or signed-license problems

Start with:

```console
powerops license status --output json
```

### No entitlement

On an authorized new installation:

```console
powerops license start-trial
powerops license status
```

The local trial cannot be reset after expiry.

### License file rejected

Check:

- the file path is correct and readable by the Service;
- the file was not edited;
- the signature uses the configured public-key identity;
- the license is within its validity period;
- the machine fingerprint matches;
- system date and time are correct.

Generate a current hashed fingerprint if the licensing owner requests it:

```console
powerops license fingerprint --output json
```

Do not send raw machine identifiers, trial seal material, or private signing keys.

### Machine mismatch after hardware or VM change

Preserve the current license status and hashed fingerprint output, then contact the authorized licensing owner. Do not alter fingerprint, trial, or signed-license files to force a match.

## Database, backup, or restore problems

### Database path unavailable

Check the installed data directory:

- Windows: `C:\ProgramData\PowerOps\data`
- Linux: `/var/lib/powerops`

Verify that the Service identity can read and write the directory and that storage is available. Do not change ownership broadly or grant access to all users.

### Backup fails

Check:

- destination directory exists;
- the Service can write the selected path;
- sufficient storage is available;
- the filename is valid for the platform;
- no security product or mount policy blocks the write.

Use a protected local destination before copying the backup through an approved channel.

### Restore is rejected

Restore validates the selected backup. Do not bypass a validation failure.

Check:

- the file came from PowerOps backup output;
- transfer did not truncate or alter it;
- the path points to the intended file;
- the Service can read it;
- the backup belongs to the intended environment and version.

### Restore partially changes expected state

Stop orchestration and further changes. Preserve logs and current state, compare the restored PowerOps inventory with actual provider state, and choose a recovery owner. Restoring the database does not reverse provider-side power or migration actions.

## Provider connectivity or authentication fails

Use this order:

1. read the Authority or Node record;
2. verify endpoint name, address, scope, profile, and enabled state;
3. verify TLS trust without disabling it;
4. check provider-side account status and least-privileged permissions;
5. confirm protected credential presence without revealing it;
6. run the smallest supported probe or health command;
7. inspect safe error details and logs.

Authority example:

```console
powerops authority vcenter get office-vcenter
powerops authority vcenter probe office-vcenter --masterpassword
```

Node example:

```console
powerops node esxi get esxi-01
powerops node esxi health esxi-01 --network
powerops node esxi health esxi-01 --authority --masterpassword
```

An observed Authority identity change is not a routine credential error. Investigate the endpoint and provider identity before considering `rebind`.

## Discovery or synchronization is incomplete

Authority discovery is read-only; synchronization upserts observed resources and reports missing resources without implicit deletion.

Check:

- `--resources all|nodes|vms` selection;
- provider permissions and inventory scope;
- pagination or provider-side visibility;
- Authority capabilities from probe;
- safe missing-resource details;
- whether the expected resource is disabled or outside the selected provider scope.

Do not delete local records solely because one discovery result omitted them.

## Network scan finds nothing or misses targets

The scan requires a local interface name:

```console
powerops device network scan --interface <interface-name>
```

Check:

- correct interface name;
- interface is up and has usable IPv4 prefixes;
- target is on a prefix owned by that interface;
- local firewall permits required probes;
- network policy allows discovery;
- timeouts and concurrency are suitable;
- the target responds to the supported probe methods.

PowerOps does not use the interface scan to traverse arbitrary routed downstream networks.

Run without `--update-inventory` first. Persist results only after reviewing them.

## Node or Virtual Machine Node health is inconsistent

Health combines different observations. Separate them:

```console
powerops node esxi health esxi-01 --network
powerops node esxi health esxi-01 --authority --masterpassword
powerops node vm health app-01 --masterpassword
powerops device network monitor
```

Possible causes include stale inventory, network reachability loss, provider authentication failure, power-state transition, incorrect assignment, wrong Authority relationship, or provider delay.

Do not respond to one inconsistent observation with a power command. Reconcile provider and PowerOps state first.

## Migration or evacuation fails

Stop retries and determine:

- whether any workload moved;
- current source and target placement;
- selected `live` or `cold` mode;
- provider capability and permissions;
- target capacity and compatibility;
- network and storage availability;
- whether source shutdown was requested or completed;
- whether orchestration also controls the same resources.

Read current state:

```console
powerops node vm get <vm-name>
powerops node <provider> get <source-node>
powerops node <provider> get <target-node>
powerops orchestration status
```

Do not restore an old PowerOps database as a way to move a workload. Provider placement must be recovered through the supported provider path.

## Orchestration behaves unexpectedly

1. Freeze automation if doing so is safe:

   ```console
   powerops orchestration freeze --masterpassword
   ```

2. Stop the affected policy:

   ```console
   powerops orchestration stop <policy-name>
   ```

3. Inspect policy, status, both plans, outage state, and logs:

   ```console
   powerops orchestration get <policy-name>
   powerops orchestration status <policy-name>
   powerops orchestration plan <policy-name> --phase securing
   powerops orchestration plan <policy-name> --phase recovering
   powerops outage status
   powerops logs follow --source orchestration --tail 100
   ```

4. Check monitored-sensor reachability, Device Group thresholds, Node Group assignments, actuator order, automatic-control settings, Service runtime master-password presence, and overlapping policies.
5. Verify actual provider state before any retry.

Freeze and stop prevent later automatic work; they do not reverse completed work and may not interrupt a provider call already in progress.

## Simulator problems

Check startup settings:

- `Simulation:Mode` is exactly `Simulated`;
- manifest path exists and is readable by the Service;
- scenario name exists in that manifest;
- simulator database path is writable;
- the Service was restarted after the change.

Then run:

```console
powerops help
powerops device network list
powerops node vm list
powerops orchestration status
```

Startup reload resets simulator inventory from the manifest and selected scenario while preserving simulator configuration. If expected changes disappear after restart, confirm whether that reset is the cause.

Do not treat a simulator mismatch as proof of live provider behavior.

## Logs and redacted diagnostic collection

Use the supported stream:

```console
powerops logs follow --source service --tail 100
powerops logs follow --source orchestration --tail 100
```

Platform locations:

- Windows: `C:\ProgramData\PowerOps\logs`
- Linux: `/var/log/powerops` and the systemd journal

Collect only:

- UTC time range;
- PowerOps package version if shown by the installed product;
- operating system and installation type;
- Service mode as an operational fact;
- safe command label, not secret-bearing raw input;
- redacted error category and message;
- affected resource names only when authorized;
- Service status;
- relevant configuration key names and non-secret values;
- whether required environment keys are present;
- recovery steps already attempted and their results.

Remove:

- password and secret values;
- complete environment dumps;
- private keys and PFX contents;
- license file contents;
- raw hardware identifiers;
- unnecessary hostnames, addresses, usernames, topology, and business data;
- unreviewed database or backup contents.

## Safe escalation

Escalate with a concise package:

```text
Time range:
Platform and installation type:
Service status:
Service endpoint and TLS error category:
Service mode:
Safe command label:
Expected result:
Actual redacted result:
Affected resource names, if approved:
Recent authorized change:
Backup availability:
Recovery already attempted:
Current risk and operator owner:
```

Do not continue experimenting when identity, target, current provider state, credential ownership, backup validity, or recovery responsibility is uncertain.
