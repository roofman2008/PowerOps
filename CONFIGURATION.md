# PowerOps Configuration

PowerOps has two configuration layers:

1. startup configuration for the Service and CLI;
2. runtime configuration managed with `powerops config` commands.

Startup settings are loaded when the process starts. Runtime configuration is stored in the PowerOps database and can be read by active workflows according to each key's behavior.

## Installed configuration files

### Windows

| File | Role |
|---|---|
| `C:\Program Files\PowerOps\service\appsettings.json` | Packaged Service defaults. The installation root may differ. |
| `C:\ProgramData\PowerOps\config\appsettings.Production.json` | Operator-managed Service override. |
| `C:\Program Files\PowerOps\cli\appsettings.json` | Installed CLI endpoint, timeout, TLS trust, and localization defaults. The installation root may differ. |

### Linux

| File | Role |
|---|---|
| `/opt/powerops/service/appsettings.json` | Packaged Service defaults. |
| `/etc/powerops/appsettings.Production.json` | Operator-managed Service override. |
| `/opt/powerops/cli/appsettings.json` | Installed CLI endpoint, timeout, TLS trust, and localization defaults. |
| `/etc/powerops/powerops.env` | Root-owned Service runtime values. Keep mode `0600`. |

Prefer the production override or environment values for operator changes. Keep password values out of JSON.

## Override order

For the installed Service, the production override is loaded after packaged defaults and environment values have final precedence. Environment names use double underscores for nested settings:

```text
Simulation__Mode
Simulation__ManifestPath
Simulation__Scenario
Database__ConnectionString
TcpServer__Tls__CertificatePath
TcpServer__Tls__CertificatePasswordEnvironmentVariable
```

The TLS password setting stores an environment-variable name. It never stores the password itself.

## Startup-only Service settings

Changing these settings requires a Service restart.

| Setting | Purpose |
|---|---|
| `TcpServer:Host` | Listener address. Packaged default is `127.0.0.1`. |
| `TcpServer:Port` | Listener port. Packaged default is `5000`. |
| `TcpServer:MaxConnections` | Maximum accepted concurrent TCP clients. |
| `TcpServer:ConnectionTimeout` | Per-client Service timeout. |
| `TcpServer:Tls:CertificatePath` | Required PFX path. The Service will not listen without a readable PFX containing a private key. |
| `TcpServer:Tls:CertificatePasswordEnvironmentVariable` | Name of the environment variable containing the PFX password. Default: `POWEROPS_TLS_CERTIFICATE_PASSWORD`. |
| `Database:ConnectionString` | SQLite connection string for normal operation. Packaged releases use SQLite. |
| `Simulation:Mode` | `Real` or `Simulated`. Default is `Real`. |
| `Simulation:ManifestPath` | Manifest JSON path used in simulated mode. |
| `Simulation:Scenario` | Optional startup scenario from the selected manifest. |
| `Simulation:Database:ConnectionString` | Separate SQLite connection string used only in simulated mode. |
| `Licensing:PublicKeyPem` | Public key used to verify offline license signatures. Never place a private signing key here. |
| `Licensing:LicensePath` | Optional installed-license path override. |
| `Licensing:TrialPath` | Optional local-trial path override. |

Packaged database paths:

- Windows: `Data Source=C:\ProgramData\PowerOps\data\powerops.db`
- Linux: `Data Source=/var/lib/powerops/powerops.db`

Packaged simulator databases use `powerops.simulator.db` in the same platform data location.

## CLI startup settings

| Setting | Purpose |
|---|---|
| `TcpServer:Host` | Service endpoint address used by the CLI. |
| `TcpServer:Port` | Service endpoint port used by the CLI. |
| `TcpClient:TimeoutMs` | End-to-end CLI connection, write, and read timeout. |
| `TcpClient:Tls:TargetHost` | Certificate-name/SNI host. Use the name covered by the Service certificate. |
| `TcpClient:Tls:PinnedCertificateSha256` | Optional exact leaf-certificate SHA-256 pin. Empty means normal trust without pinning. |
| `Localization:Culture` | Optional default human-message culture: `en`, `fr`, or `de`. |
| `Localization:FallbackCulture` | Fallback human-message culture. Default is `en`. |

CLI settings are read at CLI process startup. Open a new CLI process after changing the file or environment.

For a one-command culture selection:

```console
powerops --culture fr-FR help
powerops --culture de-DE help
```

For a process-scoped timeout override:

Windows PowerShell:

```powershell
$env:TcpClient__TimeoutMs = "120000"
powerops device network scan --interface <interface-name> --update-inventory
Remove-Item Env:TcpClient__TimeoutMs
```

Linux:

```bash
export TcpClient__TimeoutMs="120000"
powerops device network scan --interface <interface-name> --update-inventory
unset TcpClient__TimeoutMs
```

## TLS configuration

### Service side

The Service needs:

- a PFX path;
- a PFX containing a private key;
- an environment-variable name in `CertificatePasswordEnvironmentVariable`;
- a non-empty password value in that environment when the Service starts.

Packaged paths:

- Windows: `C:\ProgramData\PowerOps\config\tls\powerops-service.pfx`
- Linux: `/etc/powerops/tls/powerops-service.pfx`

### CLI side

The CLI verifies:

1. normal certificate-chain trust;
2. certificate validity and host name using `TargetHost`;
3. the optional exact SHA-256 pin when configured.

Local-lab installation configures a `localhost` target and pin for the generated certificate. For an operator-provided production certificate, configure its real host name and normal operating-system trust. Add a pin only when your certificate lifecycle includes controlled client updates during rotation.

Changing a certificate normally requires:

1. installing the new PFX and protecting its permissions;
2. updating the runtime password value through the approved secret-management process;
3. restarting the Service;
4. updating client trust or pins when required;
5. verifying `powerops help` from each intended client.

Do not disable trust verification to hide a name, chain, expiry, or pin problem.

## Runtime configuration commands

```console
powerops config list
powerops config get <key>
powerops config set <key> <value>
powerops config enable-encryption --masterpassword
powerops config disable-encryption --masterpassword
```

Examples:

```console
powerops config get orchestrator.automationFrozen --masterpassword
powerops config set orchestrator.maxAutomaticResourceCount 10 --masterpassword
powerops config list --filter orchestrator --sort-by key
```

Rules:

- direct `config set encryption.*` writes are rejected;
- `tcpServer.*` and `orchestrator.*` changes require master-password authorization;
- bare `--masterpassword` opens a masked prompt;
- unattended use should pass an environment-variable name with `--masterpassword-env`;
- `--encrypted` marks a stored value for encryption when encryption is enabled;
- sensitive values are returned only as safe masked representations.

## Common runtime key families

### TCP Service

| Key | Timing |
|---|---|
| `tcpServer.host` | Startup-only; restart required. |
| `tcpServer.port` | Startup-only; restart required. |
| `tcpServer.maxConnections` | Startup-only; restart required. |
| `tcpServer.connectionTimeoutMs` | Startup-only; restart required. |
| `tcpServer.tls.certificatePath` | Startup-only; restart required. |
| `tcpServer.tls.certificatePasswordEnvironmentVariable` | Startup-only; restart required. Stores a name, not a password. |

### Node and Virtual Machine Node timing

- `nodeDefaults.bootupTimeoutMs`
- `nodeDefaults.shutdownTimeoutMs`
- `nodeDefaults.authorityAttemptTimeoutMs`
- `nodeDefaults.powerProbeIntervalMs`
- `nodeDefaults.authorityPort`
- `virtualMachineNodeDefaults.powerStatePollingDelayMs`
- `virtualMachineNodeDefaults.powerOperationTimeoutMs`
- `virtualMachineNodeDefaults.bootupTimeoutMs`
- `virtualMachineNodeDefaults.shutdownTimeoutMs`
- `virtualMachineNodeDefaults.powerProbeIntervalMs`

These are read by the relevant operation. Confirm units with `powerops help` and current configuration descriptions; timing values use milliseconds.

### Orchestration

| Key | Purpose |
|---|---|
| `orchestrator.monitoringIntervalMs` | Background evaluation interval. |
| `orchestrator.outageDetectionThresholdMs` | Time a detected failure remains active before confirmation. |
| `orchestrator.enableAutomaticShutdown` | Allow controlled shutdown after outage confirmation when runtime authorization is available. |
| `orchestrator.enableAutomaticStartup` | Allow controlled startup during recovery when runtime authorization is available. |
| `orchestrator.automationFrozen` | Freeze automatic actuator shutdown and startup. Prefer `orchestration freeze` and `orchestration unfreeze`. |
| `orchestrator.maxAutomaticResourceCount` | Maximum expanded resources in one automatic phase; `0` disables the limit. |
| `orchestrator.recoveryStabilityThresholdMs` | Required healthy duration before recovery work. |
| `orchestrator.requireMultipleSensorFailure` | Require the configured minimum failed sensor count. |
| `orchestrator.minimumSensorsRequired` | Minimum failed monitored sensors for outage detection. |
| `orchestrator.logLevel` | Orchestration audit level. |
| `orchestrator.logPath` | Append-only orchestration audit path. Relative paths use the Service working directory. |

Read these values live, but change them only after reviewing the effect on current policies. Run `orchestration plan` after policy or safety-setting changes.

### Network discovery

Network scan keys cover ping/ARP timeouts, maximum concurrent pings, hostname and vendor lookup, identification rules, lightweight probe ports/timeouts, enrichment mode, and maximum concurrent enrichment probes. Wake-on-LAN keys cover retry count, retry delay, broadcast address, and UDP port.

Use `powerops config list --filter networkScan` and `powerops config list --filter wakeOnLan` to inspect the installed values.

## Encryption and the master password

Encryption protects sensitive stored configuration and provider credentials when enabled. The master password authorizes encryption policy changes and protected operations; it is not the PFX password.

Runtime names:

- `POWEROPS_TLS_CERTIFICATE_PASSWORD`: opens the Service TLS PFX at startup;
- `POWEROPS_ORCHESTRATION_MASTER_PASSWORD`: lets the running Service perform authorized orchestration work that needs protected values.

The interactive CLI master password is supplied with a masked prompt. The Service runtime master password must be configured in the Service environment by the installer or your approved secret-management process.

Do not lose the orchestration master password. Before rotating it, verify how current encrypted values will be read and how the running Service environment will be updated.

## Simulation

Simulation is selected at Service startup:

```json
{
  "Simulation": {
    "Mode": "Simulated",
    "ManifestPath": "simulator-topology.10.100.50.0-24.json",
    "Scenario": "normal",
    "Database": {
      "ConnectionString": "Data Source=<simulator-database-path>"
    }
  }
}
```

Available scenario names depend on the selected manifest. The packaged default manifest includes deterministic scenarios such as `normal`, `mains-outage`, `vm-node-down`, `partial-recovery`, `network-flap`, and `vcenter-migration-failure`.

Changing mode, manifest, scenario, or simulator database requires a Service restart. Startup resets simulator inventory from the manifest and selected scenario while preserving simulator configuration rows.

Simulation does not reproduce every live provider, timing, network, or failure behavior. Use it to rehearse command flow and policy intent, then perform a separate live readiness review.

## Restart checklist

After a startup-only change:

1. validate the JSON syntax without printing secret values;
2. verify the PFX path and permissions when TLS changed;
3. verify required environment-variable names are present without printing their values;
4. restart the Service;
5. run `powerops help`;
6. run `powerops license status`;
7. inspect Service status and redacted logs;
8. run read-only status commands for the affected area.

Platform commands are in the [Windows](WINDOWS.md#service-operation) and [Linux](LINUX.md#manage-the-service) guides. For failures, see [Troubleshooting](TROUBLESHOOTING.md).
