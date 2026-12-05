<p align="center"><img src="assets/logo.svg" alt="VulneraOS" width="300"></p>

# VulneraOS

[Español](README.es.md) · [www.vulneraos.com](https://www.vulneraos.com/en/)

VulneraOS finds the vulnerabilities in your network and hosts, free. It compares what is installed on every host with
public vulnerability intelligence (NVD, CISA KEV, EPSS, the advisories of each Linux distribution and Microsoft's
updates), tells you which hosts are vulnerable and what fixes them, and notifies you on Slack, Microsoft Teams or
Telegram. Connected to [PatchMon](https://patchmon.net), on the same server or another one, it can also apply the
updates for you.

This repository holds the **installers and documentation**. The software is free to use under the
[licence](LICENSE.txt); its source code is not published.

## Download

Latest release: **v0.42.1**, under [Releases](https://github.com/SoporteNISChile/vulneraos_public/releases/latest).

| | |
|---|---|
| Console (Ubuntu 22.04 / 24.04 / 26.04, amd64 or arm64) | `install.sh` + `vulneraos_0.42.1_amd64.deb` (or `_arm64.deb`) |
| Linux agent | `.deb` (Debian/Ubuntu), `.rpm` (RHEL/Rocky/AlmaLinux), `.apk` (Alpine) |
| Windows agent | `.msi` (GPO / Intune / SCCM) or `.exe` |
| Verification | `SHA256SUMS`, `SHA256SUMS.sig`, `vulneraos-release-linux-amd64` |

## Install the console

```bash
curl -fLO https://github.com/SoporteNISChile/vulneraos_public/releases/download/v0.42.1/install.sh
curl -fLO https://github.com/SoporteNISChile/vulneraos_public/releases/download/v0.42.1/vulneraos_0.42.1_amd64.deb
sudo bash install.sh
```

Then open `https://<server>/`, sign in as `admin` with the password the installer prints, and enrol agents from
**Assets → Inventory → New enrollment token**. Full guide: [docs/INSTALL.md](docs/INSTALL.md).

## Guides

- [Installation](docs/INSTALL.md): requirements, console, agents, antivirus/SmartScreen warnings, verifying downloads
- [PatchMon integration](docs/PATCHMON.md): automatic patching
- [Architecture and console reference](https://www.vulneraos.com/en/docs/)
- [Telemetry](https://www.vulneraos.com/en/telemetry/): off unless an administrator accepts; only an installation ID, the version, the number of agents and the country

## Verify a download

Every release is signed with the VulneraOS release key ([`release-public-key.txt`](release-public-key.txt)):

```bash
./vulneraos-release-linux-amd64 verify SHA256SUMS
```

## Data sources

- **NVD** (NIST): CVE catalogue and CVSS
- **CISA KEV** (CISA): Exploited in the wild
- **EPSS** (FIRST.org): Exploit probability
- **OSV.dev** (Google / OpenSSF): Ubuntu, Debian, Red Hat, Rocky, Alma, Alpine advisories
- **MSRC** (Microsoft): Windows updates per CVE
- **Nuclei templates** (ProjectDiscovery): Active verification
- **SCAP Security Guide** (ComplianceAsCode): Compliance baselines

This product uses the NVD API but is not endorsed or certified by the NVD. Each source keeps its own licence.

## Support

- Questions and bug reports: [contact form](https://www.vulneraos.com/en/contact/) or [GitHub issues](https://github.com/SoporteNISChile/vulneraos_public/issues)
- Security issues: see [SECURITY.md](SECURITY.md)
- VulneraOS is free. If it helps you, you can [contribute through PayPal](https://www.paypal.com/ncp/payment/WZK93KUZ6MEVG).
