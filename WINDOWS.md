# Install PowerOps On Windows

This guide covers the Windows x64 MSI package. It installs the PowerOps Service and CLI for local use on the same machine by default.

## Requirements

- 64-bit Windows.
- Local administrator permission for MSI installation and Windows Service changes.
- A PowerOps Windows x64 MSI package.
- An operator-owned orchestration master password.
- For an operator-provided certificate: a password-protected PFX containing the certificate and private key, trusted by CLI machines for the intended host name.

Read the [EULA](POWEROPS_EULA.txt) and [safety guide](SAFETY.md) before installation.

## Install with the MSI

1. Sign in with an account allowed to install machine software.
2. Open the PowerOps MSI.
3. Read and accept the EULA.
4. Choose the local trial option shown by setup.
5. Confirm or change the installation folder.
6. Enter and confirm the orchestration master password. The fields are masked.
7. Review the summary and start installation.

The normal MSI flow:

- installs the Windows Service named `PowerOps` with automatic startup;
- installs the CLI and adds its folder to machine `PATH`;
- starts a local, machine-bound 90-day trial;
- creates a per-machine `localhost` TLS certificate;
- stores the generated PFX password on the PowerOps Service environment;
- pins the generated certificate in the installed CLI configuration;
- enables protected configuration using the supplied orchestration master password;
- binds the packaged Service to `127.0.0.1` by default and does not add a firewall rule.

Setup stops if a Windows Service named `PowerOps` already exists. Remove the existing installation before installing a replacement package.

## Installed locations

The default application layout is:

```text
C:\Program Files\PowerOps\
  service\
    PowerOps.Service.exe
    appsettings.json
  cli\
    powerops.exe
    appsettings.json
```

Runtime state is stored separately:

```text
C:\ProgramData\PowerOps\
  config\
    appsettings.Production.json
    tls\
      powerops-service.pfx
  data\
    powerops.db
  logs\
```

If you choose a different installation folder, the `service` and `cli` folders move together. The ProgramData paths remain machine-wide runtime locations.

## Verify the installation

Open a new PowerShell window so it receives the updated machine `PATH`, then run:

```powershell
Get-Service -Name PowerOps
powerops help
powerops license status
```

Expected state:

- the Windows Service exists and is running;
- `powerops help` connects without a TLS warning;
- `powerops license status` reports an active trial or installed license.

If the command is not found, close and reopen the terminal. If the CLI cannot connect, see [Troubleshooting](TROUBLESHOOTING.md#the-cli-cannot-connect-to-the-service).

## Enable PowerShell completion

Completion is per user and is not added by the MSI:

```powershell
New-Item -ItemType File -Force -Path $PROFILE
powerops completion script powershell | Add-Content -Path $PROFILE
. $PROFILE
```

PowerShell can then suggest command areas, commands, options, and selected resource names. `cmd.exe` does not support custom PowerOps Tab completion.

For an interactive prompt with history and catalog-backed completion, run:

```console
powerops repl
```

Use `exit` or the end-of-input key for your shell to leave the prompt.

## Use an operator-provided certificate

The normal MSI flow is intended for same-machine local use. For a shared or production Service:

1. Obtain a PFX containing the Service certificate and private key.
2. Ensure the certificate name covers the host name clients will use.
3. Place the PFX at a location readable by the PowerOps Service account, normally `C:\ProgramData\PowerOps\config\tls\powerops-service.pfx`.
4. Set `TcpServer:Tls:CertificatePath` and the password-environment-variable name in `C:\ProgramData\PowerOps\config\appsettings.Production.json`.
5. Configure `POWEROPS_TLS_CERTIFICATE_PASSWORD` in the PowerOps Service environment through your approved Windows service or secret-management process.
6. Configure the installed CLI `TcpClient:Tls:TargetHost` for the certificate host name.
7. Use normal Windows certificate trust. Add `TcpClient:Tls:PinnedCertificateSha256` only when your operating model requires an exact leaf-certificate pin.
8. Restart the Service and verify `powerops help` from each intended CLI machine.

Do not put the PFX password in JSON, a command argument, a transcript, or a support message. Do not reuse the generated local certificate for shared production access.

See [Configuration](CONFIGURATION.md#tls-configuration) for the setting roles.

## Service operation

Read status:

```powershell
Get-Service -Name PowerOps
```

Start or stop the Service from an elevated PowerShell window:

```powershell
Start-Service -Name PowerOps
Stop-Service -Name PowerOps
```

Restart after changing startup-only TLS, database, simulation, or localization defaults:

```powershell
Restart-Service -Name PowerOps
powerops help
```

Use Windows Event Viewer and `C:\ProgramData\PowerOps\logs` for Service diagnostics. Use `powerops logs follow` for the supported live log stream.

## Install a signed license

The local trial is machine-bound. To install an offline signed license:

```powershell
powerops license fingerprint --output json
powerops license set --file "C:\secure\licenses\powerops-license.json"
powerops license status
```

The fingerprint output contains hashed evidence rather than raw hardware identifiers. Protect the signed license file as an entitlement record.

## Uninstall

Use Windows Settings or Apps and Features to uninstall PowerOps.

Uninstall:

- stops and removes the `PowerOps` Windows Service;
- removes the CLI entry from machine `PATH`;
- removes installed application files below the selected installation root.

Runtime configuration, database files, logs, generated TLS material, and license/trial state under `C:\ProgramData\PowerOps` may remain when created or changed after installation. This protects operator data from automatic deletion.

If you intend to remove retained data, back up anything needed, verify the exact `C:\ProgramData\PowerOps` target, stop the Service, and remove it through your normal administrative process. This action is not reversible without a backup.

## Next steps

- [User manual](USER_MANUAL.md)
- [Command reference](COMMANDS.md)
- [Configuration](CONFIGURATION.md)
- [Safety](SAFETY.md)
- [Troubleshooting](TROUBLESHOOTING.md)
