# Installation

[Español](INSTALL.es.md) · [www.vulneraos.com](https://www.vulneraos.com/)

VulneraOS has two parts: the **console** (one Ubuntu server, with its own PostgreSQL database and web interface) and the
**agents** (one per host you want assessed precisely). The console can also scan hosts over the network without an agent.

## Requirements

| | Console | Linux agent | Windows agent |
|---|---|---|---|
| Operating system | Ubuntu 22.04, 24.04 or 26.04 LTS | Ubuntu, Debian, RHEL, Rocky Linux, AlmaLinux, Alpine | Windows 10/11, Windows Server 2016 or later |
| Architecture | amd64 or arm64 | amd64 or arm64 | x64 or ARM64 |
| Resources | 2 vCPU, 4 GB RAM, 20 GB disk (more for large networks) | a few MB of RAM, runs unprivileged | a few MB of RAM |
| Network | HTTPS 443/tcp for users, 8443/tcp for agents; outbound HTTPS for vulnerability data | outbound 8443/tcp to the console only | outbound 8443/tcp to the console only |

Agents never open a listening port: they connect out to the console with mutual TLS.

## Downloads

Current version: **0.42.7**. Every file is listed in `SHA256SUMS`, signed with the VulneraOS release key
(see [Verify the downloads](#verify-the-downloads)). All releases: [GitHub](https://github.com/SoporteNISChile/vulneraos_public/releases).

| File | For |
|---|---|
| [`install.sh`](https://github.com/SoporteNISChile/vulneraos_public/releases/download/v0.42.7/install.sh) | Console installer (Ubuntu) |
| [`vulneraos_0.42.7_amd64.deb`](https://github.com/SoporteNISChile/vulneraos_public/releases/download/v0.42.7/vulneraos_0.42.7_amd64.deb) · [`arm64`](https://github.com/SoporteNISChile/vulneraos_public/releases/download/v0.42.7/vulneraos_0.42.7_arm64.deb) | Console package |
| [`vulneraos-agent_0.42.7_amd64.deb`](https://github.com/SoporteNISChile/vulneraos_public/releases/download/v0.42.7/vulneraos-agent_0.42.7_amd64.deb) · [`arm64`](https://github.com/SoporteNISChile/vulneraos_public/releases/download/v0.42.7/vulneraos-agent_0.42.7_arm64.deb) | Linux agent, Debian/Ubuntu |
| [`vulneraos-agent_0.42.7_amd64.rpm`](https://github.com/SoporteNISChile/vulneraos_public/releases/download/v0.42.7/vulneraos-agent_0.42.7_amd64.rpm) · [`arm64`](https://github.com/SoporteNISChile/vulneraos_public/releases/download/v0.42.7/vulneraos-agent_0.42.7_arm64.rpm) | Linux agent, RHEL/Rocky/AlmaLinux |
| [`vulneraos-agent_0.42.7_amd64.apk`](https://github.com/SoporteNISChile/vulneraos_public/releases/download/v0.42.7/vulneraos-agent_0.42.7_amd64.apk) · [`arm64`](https://github.com/SoporteNISChile/vulneraos_public/releases/download/v0.42.7/vulneraos-agent_0.42.7_arm64.apk) | Linux agent, Alpine |
| [`vulneraos-agent_0.42.7_amd64.msi`](https://github.com/SoporteNISChile/vulneraos_public/releases/download/v0.42.7/vulneraos-agent_0.42.7_amd64.msi) | Windows agent, MSI for GPO / Intune / SCCM |
| [`vulneraos-agent_0.42.7_amd64.exe`](https://github.com/SoporteNISChile/vulneraos_public/releases/download/v0.42.7/vulneraos-agent_0.42.7_amd64.exe) · [`arm64`](https://github.com/SoporteNISChile/vulneraos_public/releases/download/v0.42.7/vulneraos-agent_0.42.7_arm64.exe) | Windows agent, executable |
| [`SHA256SUMS`](https://github.com/SoporteNISChile/vulneraos_public/releases/download/v0.42.7/SHA256SUMS) · [`SHA256SUMS.sig`](https://github.com/SoporteNISChile/vulneraos_public/releases/download/v0.42.7/SHA256SUMS.sig) · [`vulneraos-release-linux-amd64`](https://github.com/SoporteNISChile/vulneraos_public/releases/download/v0.42.7/vulneraos-release-linux-amd64) | Checksums, signature and verification tool |

You do not need to download the agents by hand: the console serves them and gives you a ready-made install command
(see [Install the agents](#install-the-agents)). The packages above are for offline or managed deployments.

## Install the console

On a fresh Ubuntu server, as a user with `sudo`, one fixed command always installs the latest release:

```bash
curl -fsSL https://github.com/SoporteNISChile/vulneraos_public/releases/latest/download/install.sh | sudo bash
```

Prefer to read the script before running it? Download it and the package, then run it by hand:

```bash
cd ~
curl -fLO https://github.com/SoporteNISChile/vulneraos_public/releases/download/v0.42.7/install.sh
curl -fLO https://github.com/SoporteNISChile/vulneraos_public/releases/download/v0.42.7/vulneraos_0.42.7_amd64.deb   # or _arm64.deb
sudo bash install.sh
```

The installer:

1. checks the Ubuntu version and the architecture;
2. installs PostgreSQL from Ubuntu and creates the database with a dedicated, non-superuser role (row-level security on every table);
3. installs the package: the `vulneraos` service, its configuration in `/etc/vulneraos/` and its data in `/var/lib/vulneraos/`;
4. applies the database migrations and starts the service;
5. opens 443/tcp and 8443/tcp in UFW if UFW is active;
6. prints the console address and the **initial `admin` password, shown only once**.

Open `https://<server-address>/` (the certificate is self-signed at first; install your own under
*Settings → Security*). Sign in as `admin`: the console asks you to set up a **second factor** (authenticator app or passkey)
and shows ten recovery codes. Then:

1. **Wait for the vulnerability data.** The first synchronisation (NVD, CISA KEV, EPSS, distribution advisories, Microsoft)
   downloads the full CVE history, so it is by far the slowest: allow **about 30 minutes** the first time without an NVD
   API key (later syncs are incremental and quick). Until it finishes, scans will not find anything. Progress is under
   *Vulnerabilities → Vulnerability intelligence*, where you can also add a free NVD API key to make it faster.
2. **Set the authorised scan scope** in `/etc/vulneraos/config.yaml` (`scan.allowed_ranges`) and restart the service:
   `sudo systemctl restart vulneraos`. The console only scans addresses inside it.
3. **Create users** under *Settings → Users* and, if needed, custom roles under *Settings → Roles*.

### Upgrade

The same fixed command installs the newest release over an existing one — it always points at the latest version:

```bash
curl -fsSL https://github.com/SoporteNISChile/vulneraos_public/releases/latest/download/install.sh | sudo bash
```

Or, with a specific package you downloaded:

```bash
cd ~
curl -fLO https://github.com/SoporteNISChile/vulneraos_public/releases/download/v0.42.7/vulneraos_0.42.7_amd64.deb
sudo apt install ./vulneraos_0.42.7_amd64.deb
```

Before restarting, the package writes a database backup to `/var/lib/vulneraos/backups/`. Already-downloaded CVE data is
kept, and agents keep working and update themselves from the console.

### Backup

- Database: `sudo -u postgres pg_dump -Fc vulneraos > vulneraos.dump`
- Files: `/etc/vulneraos/` and `/var/lib/vulneraos/` (it contains the agent CA and `secrets/master.key`; without the master
  key stored credentials cannot be decrypted).

## Install the agents

Agents give an exact assessment: they read the installed packages and compare them with the advisories of the host's own
distribution, so security fixes backported by the vendor are not reported as vulnerabilities.

In the console open **Assets → Inventory → New enrollment token**. Choose how many hosts may use the token and for how long.
The console then shows the commands below with your console address, the token and the console's key pin already filled in.

### Linux

Run on the host, as root, through an SSH session:

```bash
curl -fsSk --pinnedpubkey 'sha256//<pin>' https://<console>/agent/install.sh | sudo bash -s -- --token <token>
```

The script downloads the agent from your console (checking the console's key, not a public CA), installs the package for
the distribution, enrols the host and starts the `vulneraos-agent` service. The agent runs as an unprivileged user; a small
root helper only runs when the console asks for an agent update or a compliance task.

With the package already installed (for example from the downloads above, or your own repository):

```bash
sudo apt install ./vulneraos-agent_0.42.7_amd64.deb        # Debian/Ubuntu
sudo dnf install ./vulneraos-agent_0.42.7_amd64.rpm        # RHEL/Rocky/AlmaLinux
sudo apk add --allow-untrusted ./vulneraos-agent_0.42.7_amd64.apk   # Alpine
sudo vulneraos-agent enroll -server <console>:8443 -token <token> -pin 'sha256//<pin>'
```

### Windows

In PowerShell **as administrator**, paste the command the console shows. It downloads `install.ps1` from your console,
checks its SHA-256 and installs the agent as a Windows service, plus a status icon in the notification area for every user.

For mass deployment use the MSI silently (GPO startup script, Intune, SCCM):

```powershell
msiexec /i vulneraos-agent_0.42.7_amd64.msi SERVER=<console>:443 PIN=sha256//<pin> TOKEN=<token> /qn
```

Upgrades keep the enrolment: `SERVER`, `PIN` and `TOKEN` are only needed the first time.

> The Windows agent is not Authenticode-signed yet. SmartScreen may warn about an unknown publisher when the file comes from
> a browser download; the PowerShell command and the MSI are not affected. Verify the file with `SHA256SUMS`, and see
> [Antivirus, antimalware and SmartScreen warnings](#antivirus-antimalware-and-smartscreen-warnings) if a security product blocks it.

### Check an agent

The host appears under **Assets → Inventory** within a minute, with its first inventory. On the host:

```bash
sudo vulneraos-agent status     # Linux
```

On Windows the status icon is green when the agent is connected and nothing is pending, amber or red when vulnerabilities
with a fix remain, and grey when the console cannot be reached.

## Antivirus, antimalware and SmartScreen warnings

Some security products flag the VulneraOS agent, or block it, although it is not malicious. The agent is a new program
that is **not code-signed yet**, installs a service, reads the installed software and the listening ports, and updates
itself: behaviour that reputation and heuristic engines treat with suspicion until a file is widely known. The console's
network scans can also raise alerts in an IDS/IPS or EDR, as any vulnerability scanner does.

**Before allowing anything, check that the file is genuine.** Download it only from the
[GitHub releases](https://github.com/SoporteNISChile/vulneraos_public/releases) or from your own console, and [verify it](#verify-the-downloads) against the signed
`SHA256SUMS`. If the signature or the checksum does not match, do not allow the file: delete it and tell us through the
[contact form](https://www.vulneraos.com/contact/).

Allow only what is needed: the exact file or folder below, never a whole drive, and never by turning protection off.

### Windows SmartScreen

When the `.exe` or `.msi` comes from a browser download, SmartScreen may show "Windows protected your PC":

- choose **More info → Run anyway**; or
- before running it, right-click the file → **Properties** → tick **Unblock** → **OK**; or, in PowerShell,
  `Unblock-File .\vulneraos-agent_0.42.7_amd64.msi`.

The PowerShell install command and the silent MSI install (GPO, Intune, SCCM) do not trigger SmartScreen. On a domain,
adding the console address to the *Local intranet* zone by GPO also avoids the prompt.

### Microsoft Defender

If Defender quarantined the agent:

1. Open **Windows Security → Virus & threat protection → Protection history**.
2. Select the VulneraOS item, check that the path is `C:\Program Files\VulneraOS Agent\vulneraos-agent.exe`, and choose
   **Actions → Allow on device** (or **Restore**).

To prevent it from happening again, exclude only the agent's process, in PowerShell as administrator:

```powershell
Add-MpPreference -ExclusionProcess "C:\Program Files\VulneraOS Agent\vulneraos-agent.exe"
```

For many computers, set the same exclusion centrally (Group Policy *Microsoft Defender Antivirus → Exclusions*, or an
Intune antivirus policy). The folder `C:\Program Files\VulneraOS Agent\` can only be written by administrators.

### Other antivirus and EDR products

In your product's management console, allow the agent by its **SHA-256 hash** (from `SHA256SUMS`), which is safer than a
path: a modified file no longer matches. The hash changes with every version, so update the rule when agents update, or
allow the path `C:\Program Files\VulneraOS Agent\vulneraos-agent.exe` (Windows) or `/usr/bin/vulneraos-agent` (Linux)
if your product supports path rules only.

### Report a false positive

Reporting the detection helps every user: submit the file to
[Microsoft](https://www.microsoft.com/en-us/wdsi/filesubmission) or to your vendor's false-positive form, and let us know
through the [contact form](https://www.vulneraos.com/contact/) so we can follow it up. Authenticode signing of the Windows agent is
planned and will remove most of these warnings.

### Network scans and IDS/IPS

Network scans probe ports and services, and at levels L2–L3 they send test payloads. Intrusion detection systems will
notice them. Tell your security team before scanning, and, if they agree, mark the console's address as an authorised
scanner in the IDS/IPS so real alerts are not buried. Agent-based scans send no traffic to the hosts.

## Verify the downloads

Each release ships `SHA256SUMS` and its Ed25519 signature `SHA256SUMS.sig`. The release public key is:

```
PsIFQipJeEAv1Ek+pO+xWJ6gnvsZzOIMEWuJv0boVc0=
```

With the verification tool next to the downloaded files:

```bash
chmod +x vulneraos-release-linux-amd64
./vulneraos-release-linux-amd64 verify SHA256SUMS
```

It checks the signature and every listed file present. Without the tool, `sha256sum -c --ignore-missing SHA256SUMS` checks
integrity only. Agent self-updates are verified automatically against the same key.

## Connect PatchMon

VulneraOS finds what is vulnerable; [PatchMon](https://patchmon.net) applies the updates. With the integration enabled, the
console can ask PatchMon to patch a vulnerable host, by hand or automatically after each scan. PatchMon can run on the
same server as VulneraOS or on another one. See the [PatchMon integration guide](PATCHMON.md).
