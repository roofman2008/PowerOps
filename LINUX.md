# Install PowerOps On Linux

This guide covers the Linux x64 tarball. The package installs the PowerOps Service under systemd and exposes the `powerops` CLI through `/usr/local/bin/powerops`.

## Requirements

- 64-bit Linux.
- systemd.
- Bash.
- OpenSSL.
- `tar`.
- root permission for installation and Service management.
- A PowerOps Linux x64 tarball.
- An operator-owned orchestration master password.
- For an operator-provided certificate: a password-protected PFX containing the certificate and private key.

Read the [EULA](POWEROPS_EULA.txt) and [safety guide](SAFETY.md) before installation.

## Extract the package

Use a private temporary directory and substitute the actual package filename:

```bash
mkdir -p /tmp/powerops-package
tar -xzf powerops-linux-x64-<version>.tar.gz -C /tmp/powerops-package
cd /tmp/powerops-package
```

Do not extract an untrusted package as root. Review its origin and integrity before installation.

## Interactive installation

Run the installer included in the extracted package:

```bash
sudo bash ./install-linux-service.sh
```

The interactive flow:

1. displays the EULA;
2. asks you to accept its terms;
3. asks for license mode, with the local trial as the default;
4. prompts for the mandatory orchestration master password;
5. installs and enables the Service;
6. starts the Service when TLS material and required environment values are ready;
7. verifies the installed CLI.

The local trial is machine-bound and lasts 90 days. Install an offline signed license later with `powerops license set --file <path>`.

## Unattended local-lab installation

Supply the orchestration master password through a process environment value, pass its name to the installer, and generate local TLS:

```bash
export POWEROPS_SETUP_ORCHESTRATION_MASTER_PASSWORD="<runtime-master-password>"

sudo --preserve-env=POWEROPS_SETUP_ORCHESTRATION_MASTER_PASSWORD \
  bash ./install-linux-service.sh \
  --accept-eula \
  --license-mode trial \
  --generate-local-tls \
  --orchestration-master-password-env POWEROPS_SETUP_ORCHESTRATION_MASTER_PASSWORD

unset POWEROPS_SETUP_ORCHESTRATION_MASTER_PASSWORD
```

Generated local TLS:

- creates `/etc/powerops/tls/powerops-service.pfx`;
- stores its runtime password in root-owned `/etc/powerops/powerops.env`;
- writes the non-secret leaf SHA-256 pin to `/etc/powerops/tls/powerops-service.sha256`;
- configures the installed CLI target host and pin;
- restarts the Service and verifies `powerops help`.

Use this mode for local or isolated lab operation. Do not reuse the generated certificate for shared production access.

## Install with an operator-provided PFX

Pass secret values by environment-variable name rather than including them in the command:

```bash
export POWEROPS_SETUP_TLS_PASSWORD="<pfx-password>"
export POWEROPS_SETUP_ORCHESTRATION_MASTER_PASSWORD="<runtime-master-password>"

sudo --preserve-env=POWEROPS_SETUP_TLS_PASSWORD,POWEROPS_SETUP_ORCHESTRATION_MASTER_PASSWORD \
  bash ./install-linux-service.sh \
  --accept-eula \
  --license-mode trial \
  --tls-certificate-path /secure/path/powerops-service.pfx \
  --tls-password-env POWEROPS_SETUP_TLS_PASSWORD \
  --orchestration-master-password-env POWEROPS_SETUP_ORCHESTRATION_MASTER_PASSWORD

unset POWEROPS_SETUP_TLS_PASSWORD
unset POWEROPS_SETUP_ORCHESTRATION_MASTER_PASSWORD
```

The installer verifies that OpenSSL can open the PFX and that it contains a private key, copies it to `/etc/powerops/tls/powerops-service.pfx`, and records runtime values in the root-owned Service environment file. It does not pin an operator-provided certificate by default. Use normal operating-system trust, or add a pin to the CLI when an exact leaf-certificate constraint is part of your operating policy.

Existing runtime values are preserved unless you use the matching `--replace-*` option. This prevents an unattended reinstall from silently rotating the TLS or orchestration master password. Generated or repaired local TLS replaces the TLS password because the new PFX and its password must match.

## Installed locations

| Path | Purpose |
|---|---|
| `/opt/powerops/service` | PowerOps Service application |
| `/opt/powerops/cli` | PowerOps CLI application |
| `/usr/local/bin/powerops` | CLI entry point |
| `/etc/systemd/system/powerops.service` | systemd unit |
| `/etc/powerops/appsettings.Production.json` | Service production override |
| `/etc/powerops/powerops.env` | Root-owned runtime secret values |
| `/etc/powerops/tls` | Service PFX and optional non-secret pin file |
| `/etc/powerops/trial` | Machine-bound local trial data |
| `/var/lib/powerops` | SQLite database data |
| `/var/log/powerops` | PowerOps log files |

Keep `/etc/powerops/powerops.env` owned by root with mode `0600`. Do not print its contents.

## Verify the installation

```bash
systemctl status powerops --no-pager
powerops help
powerops license status
```

Expected state:

- `powerops.service` is active;
- the CLI connects without a TLS warning;
- license status reports an active trial or installed license.

If the Service is not active, inspect status and logs without exposing environment values:

```bash
systemctl status powerops --no-pager
journalctl -u powerops.service -n 120 --no-pager
sudo ls -l /etc/powerops/powerops.env /etc/powerops/tls/powerops-service.pfx
sudo awk -F= '/^[A-Za-z_][A-Za-z0-9_]*=/ { print $1 " present" }' /etc/powerops/powerops.env
```

## Enable shell completion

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

For an interactive prompt with history and catalog-backed completion:

```console
powerops repl
```

## Manage the Service

```bash
sudo systemctl start powerops
sudo systemctl stop powerops
sudo systemctl restart powerops
systemctl status powerops --no-pager
```

Restart after changing startup-only TLS, database, simulation, or localization settings, then verify:

```bash
sudo systemctl restart powerops
powerops help
```

## Repair generated local TLS

If the locally generated certificate was deleted or intentionally rotated:

```bash
sudo bash ./install-linux-service.sh --accept-eula --repair-local-tls
```

This creates a new local PFX and matching runtime password, updates the CLI pin, restarts the Service, and verifies the CLI. Existing clients pinned to the previous certificate must be updated.

Do not use repair as a response to an unexplained certificate change. First verify the host, package, configuration ownership, and whether the change was authorized.

## Install a signed license

```bash
powerops license fingerprint --output json
powerops license set --file /secure/licenses/powerops-license.json
powerops license status
```

The fingerprint output contains hashed evidence rather than raw hardware identifiers. Protect the signed license file as an entitlement record.

## Uninstall or purge

Use the package-provided uninstaller from the same trusted extracted package version.

Normal uninstall stops and removes the systemd Service and installed application binaries while preserving configuration, TLS material, licenses/trial state, database files, and logs.

The uninstaller's `--purge` option also removes retained configuration and data. Purge is destructive. Before using it:

1. run a database backup;
2. copy any required configuration, license, TLS, and audit material to protected storage;
3. verify that the target machine is correct;
4. stop and inspect the Service;
5. obtain explicit approval for permanent deletion.

After uninstall, verify the result with:

```bash
systemctl status powerops --no-pager
command -v powerops
```

## Next steps

- [User manual](USER_MANUAL.md)
- [Command reference](COMMANDS.md)
- [Configuration](CONFIGURATION.md)
- [Safety](SAFETY.md)
- [Troubleshooting](TROUBLESHOOTING.md)
