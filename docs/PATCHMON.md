# PatchMon integration

[Español](PATCHMON.es.md) · [www.vulneraos.com](https://www.vulneraos.com/en/)

VulneraOS finds which hosts are vulnerable and which packages fix them. [PatchMon](https://patchmon.net) is an open-source
patch management platform with its own agent that installs updates. Together, the console can patch a vulnerable host
from the same screen where it shows the problem, then verify that the vulnerabilities are gone.

PatchMon is a separate product with its own installation. It can run **on the same server as VulneraOS or on another
one**; VulneraOS only needs to reach its URL.

## How it works

1. A scan (or an agent inventory) shows a host as **Vulnerable** or **Warning**: it has vulnerabilities with an available fix.
2. You press **Patch now** (or a scan finishes with automatic patching enabled).
3. If the host's last analysis is older than 24 hours, VulneraOS first asks its agent for a fresh inventory, so it never
   patches on stale results. The patch is sent only if the host is still vulnerable.
4. VulneraOS asks PatchMon to update that host: only the vulnerable packages, or all pending updates, as you choose.
5. PatchMon's agent installs the updates. VulneraOS follows the run (queued, awaiting approval, patching, patched, failed)
   and whether a restart is required.
6. VulneraOS runs a **verification scan** and reports whether every patched vulnerability is fixed, fixed only after a
   restart, or still present.

A host can be patched only when it runs **both agents**: the VulneraOS agent (active) and the PatchMon agent.

## Requirements

- PatchMon **2.x** with the patching module, reachable from the VulneraOS console (HTTPS recommended).
- The PatchMon agent installed on the hosts you want to patch.
- The VulneraOS agent installed on the same hosts (see [Installation](INSTALL.md#install-the-agents)).
- In VulneraOS, a user with the **System settings** permission to configure the integration and the **Patch** permission to
  patch.

## Prepare PatchMon

1. **API token** (used to list hosts): in PatchMon open *Settings → Integrations*, create a token of type **API** with the
   scope `host:get`. Copy the key and the secret.
2. **Service user** (used to send patch instructions): create a PatchMon user with the **manage patching** permission and
   **without MFA**. Use it only for VulneraOS.
3. Decide how cautious to be at first: PatchMon can hold runs **pending approval**, and each host can have a patch policy
   window.

## Configure VulneraOS

In the console open **Settings → Integrations → PatchMon**:

| Setting | What it does |
|---|---|
| Enable PatchMon integration | Turns the integration on. |
| PatchMon URL | Address of PatchMon, e.g. `https://patchmon.example.local`. Plain HTTP shows a warning: the credentials would travel unencrypted. |
| API token key / secret | The token with scope `host:get`. |
| Service user / password | The user with "manage patching". |
| Patch automatically after every completed scan | Sends patch instructions for every vulnerable host when a scan finishes. |
| What to patch | Only the vulnerable packages, or all pending updates. |
| Minimum severity | Ignore hosts whose vulnerabilities are all below this severity. |
| Do not re-send to a host within (hours) | Avoids repeated runs on the same host. |
| Run immediately | Ignore the host's patch policy window in PatchMon. |
| Create the run pending approval in PatchMon | Someone must approve each run in PatchMon before it starts. |

Press **Test connection**: it shows how many hosts PatchMon has and checks the service user. Secrets are stored encrypted.

> Patching changes production systems and may restart services. Start with approval or the host policy window until you
> trust the workflow.

## Host links

Each VulneraOS agent is linked once to one PatchMon host, by PatchMon's own host ID. After that only this link decides
which machine is patched, never a guess by IP address or name. Agents are linked automatically when their hostname matches
exactly one PatchMon host. In **Settings → Integrations → Host links** you can see every link and set or change one by hand
(for example when two machines share a name).

## Where you can patch

- **Assets → Inventory**: per host (**Patch now** or **Re-analyse and patch**), the selected hosts, or all vulnerable hosts
  in view. The **VulneraOS + PatchMon** filter shows the hosts that can be patched.
- A host's page: patch panel with the last runs, restart status and verification result.
- A scan's **Hosts** tab: **Patch all hosts**.
- Automatically: the **Patch automatically with PatchMon when the scan finishes** option of a scan or schedule, or the global
  setting above.

When a host cannot be patched the console says why: integration disabled, not scanned, no active agent, not registered in
PatchMon, no vulnerable package with a fix, PatchMon unreachable, ambiguous match, or not linked yet.

## Notifications

Add the **Patch sent to PatchMon** event to a Slack, Microsoft Teams or Telegram channel (*Settings → Notifications*) to be
told each time VulneraOS asks PatchMon to patch a host, automatically or by hand, and when a request fails.
