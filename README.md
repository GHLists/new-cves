# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-18 15:20 UTC

New CVEs published between 2026-12-18 14:21 UTC and 2026-12-18 15:20 UTC.

[Full CSV](data/new-cves-2026-12-18T15-20-18-578111Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-18 15:18:15 | [CVE-2026-114480](https://nvd.nist.gov/vuln/detail/CVE-2026-114480) | Medium | 4.8 | bt_rfcomm_dlc_connect() in subsys/bluetooth/host/classic/rfcomm.c arms the DLC's 60-second connection timer (dlc->rtx_w… |
| 2026-12-18 15:18:16 | [CVE-2026-114481](https://nvd.nist.gov/vuln/detail/CVE-2026-114481) | Medium | 5.7 | The Zephyr Bluetooth LE controller (subsys/bluetooth/controller) acting as an ISO Synchronized Receiver stores BIS PDUs… |
| 2026-12-18 15:18:16 | [CVE-2026-114482](https://nvd.nist.gov/vuln/detail/CVE-2026-114482) | Medium | 6.4 | The Bluetooth Classic (BR/EDR) L2CAP receive path in subsys/bluetooth/host/classic/l2cap_br.c handed the incoming ACL b… |
| 2026-12-18 15:18:17 | [CVE-2026-114483](https://nvd.nist.gov/vuln/detail/CVE-2026-114483) | Medium | 5.3 | The Bosch M_CAN CAN controller driver (drivers/can/can_mcan.c) can call a NULL Tx completion callback from interrupt co… |
| 2026-12-18 15:18:17 | [CVE-2026-114484](https://nvd.nist.gov/vuln/detail/CVE-2026-114484) | Medium | 6.4 | The ext2 file system implementation in subsys/fs/ext2/ext2_impl.c writes out of bounds in memory when it removes a dire… |
| 2026-12-18 15:18:17 | [CVE-2026-114587](https://nvd.nist.gov/vuln/detail/CVE-2026-114587) | High | 7.1 | The MCP251xFD CAN driver (drivers/can/can_mcp251xfd.c) copies the raw 4-bit DLC from a received RX object into struct c… |
| 2026-12-18 15:18:17 | [CVE-2026-114588](https://nvd.nist.gov/vuln/detail/CVE-2026-114588) | High | 7.0 | The Ambiq Apollo510 I2S driver (drivers/i2s/i2s_ambiq.c) has a double free. i2s_ambiq_write() waits for a free DMA buff… |
| 2026-12-18 15:18:18 | [CVE-2026-132058](https://nvd.nist.gov/vuln/detail/CVE-2026-132058) | Critical | 10.0 | Perfex CRM is vulnerable to insecure deserialization of untrusted data at the /admin/authentication/ endpoint. The auto… |
| 2026-12-18 15:18:18 | [CVE-2026-135357](https://nvd.nist.gov/vuln/detail/CVE-2026-135357) | Medium | 5.3 | Server-side request forgery in the instance and custom volume migration handling in LXD allows an authenticated client… |
| 2026-12-18 15:18:18 | [CVE-2026-135370](https://nvd.nist.gov/vuln/detail/CVE-2026-135370) | Medium | 6.8 | Improper certificate validation in the Go client used by LXC in LXD allows a network attacker in a adversary-in-the-mid… |
| 2026-12-18 15:18:20 | [CVE-2026-146868](https://nvd.nist.gov/vuln/detail/CVE-2026-146868) | Critical | 9.9 | An arbitrary file upload vulnerability in the MiCollab Client Service component of Mitel MiCollab and MiVoice Business… |
| 2026-12-18 15:18:22 | [CVE-2026-148623](https://nvd.nist.gov/vuln/detail/CVE-2026-148623) | Medium | 4.9 | Velociraptor’s secrets feature is meant to let people use credentials without seeing them. However, the http_client() p… |
| 2026-12-18 15:18:29 | [CVE-2026-153030](https://nvd.nist.gov/vuln/detail/CVE-2026-153030) | Medium | 6.0 | Uncontrolled resource consumption in finit_module syscall interception in LXD allows a privileged container user to deg… |
| 2026-12-18 15:18:29 | [CVE-2026-153035](https://nvd.nist.gov/vuln/detail/CVE-2026-153035) | Medium | 5.7 | Missing release of memory after effective lifetime in idmapped-mount probing in LXD allows an authenticated user with c… |
| 2026-12-18 15:18:29 | [CVE-2026-153036](https://nvd.nist.gov/vuln/detail/CVE-2026-153036) | Medium | 6.8 | Missing release of resource after effective lifetime in setxattr syscall interception in LXD allows an unprivileged con… |
| 2026-12-18 15:18:29 | [CVE-2026-153037](https://nvd.nist.gov/vuln/detail/CVE-2026-153037) | Medium | 6.4 | Exposure of resource to wrong sphere in sched_setscheduler syscall interception in LXD allows a container process with… |
| 2026-12-18 15:18:29 | [CVE-2026-153041](https://nvd.nist.gov/vuln/detail/CVE-2026-153041) | Medium | 5.4 | Incorrect authorization in OVN network ACL enforcement in LXD allows an instance on an OVN network to bypass ACL drop r… |
| 2026-12-18 15:18:30 | [CVE-2026-153042](https://nvd.nist.gov/vuln/detail/CVE-2026-153042) | Medium | 4.2 | Insufficient session expiration in client access revocation in LXD allows a client whose access has been removed or nar… |
| 2026-12-18 15:18:30 | [CVE-2026-153043](https://nvd.nist.gov/vuln/detail/CVE-2026-153043) | Medium | 6.5 | Incorrect authorization in bridged NIC network ACL and security filtering in LXD allows an instance on a managed bridge… |
| 2026-12-18 15:18:30 | [CVE-2026-153052](https://nvd.nist.gov/vuln/detail/CVE-2026-153052) | High | 7.5 | Allocation of resources without limits or throttling in pre-authentication API handling in LXD allows an unauthenticate… |
| 2026-12-18 15:18:32 | [CVE-2026-155117](https://nvd.nist.gov/vuln/detail/CVE-2026-155117) | High | 7.8 | A vulnerability in the NuPoint Unified Messaging (NPM) component of Mitel MiCollab through 10.3 (10.3.0.18) could allow… |
| 2026-12-18 15:18:32 | [CVE-2026-155119](https://nvd.nist.gov/vuln/detail/CVE-2026-155119) | Critical | 9.8 | A command injection vulnerability in the NuPoint Unified Messaging (NPM) component of Mitel MiCollab through 10.3 (10.3… |
| 2026-12-18 15:18:32 | [CVE-2026-155120](https://nvd.nist.gov/vuln/detail/CVE-2026-155120) | Critical | 10.0 | A command injection vulnerability in the NuPoint Unified Messaging (NPM) component of Mitel MiCollab through 10.3 (10.3… |
| 2026-12-18 15:18:32 | [CVE-2026-155121](https://nvd.nist.gov/vuln/detail/CVE-2026-155121) | Critical | 10.0 | A command injection vulnerability in the NuPoint Unified Messaging (NPM) component of Mitel MiCollab through 10.3 (10.3… |
| 2026-12-18 15:18:33 | [CVE-2026-155683](https://nvd.nist.gov/vuln/detail/CVE-2026-155683) | High | 7.3 | A flaw was found in accountsservice. An authenticated local user can exploit this vulnerability by submitting password… |
| 2026-12-18 15:18:33 | [CVE-2026-155719](https://nvd.nist.gov/vuln/detail/CVE-2026-155719) | High | 8.6 | The XWiki ShowHide Macro is an extension that shows and hides content with simple animations. It is not bundled with XW… |
| 2026-12-18 15:18:34 | [CVE-2026-66960](https://nvd.nist.gov/vuln/detail/CVE-2026-66960) | Low | 3.3 | An improper code signing issue in the HCL AppScan Source installation executable causes Windows to flag the installer a… |
| 2026-12-18 15:18:34 | [CVE-2026-66962](https://nvd.nist.gov/vuln/detail/CVE-2026-66962) | Low | 2.5 | Use of Components with Known Vulnerabilities in bundled third-party Java Archive (.jar) and Dynamic Link Library (.dll)… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
